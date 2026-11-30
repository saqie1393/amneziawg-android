# SPDX-License-Identifier: Apache-2.0
#
# Copyright © 2017-2023 WireGuard LLC. All Rights Reserved.

cmake_minimum_required(VERSION 3.4.1)
project("AmneziaWG")
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_LIBRARY_OUTPUT_DIRECTORY}")
add_link_options(LINKER:--build-id=none)
add_link_options(-Wl,-z,max-page-size=16384)
set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -Wl,-z,max-page-size=16384")
add_compile_options(-Wall -Werror)

# awg-quick picks amneziawg-go (userspace) for any config that sets an AmneziaWG
# parameter (Jc, S1, H1, ...), even when the kernel module is loaded. The app only
# uses awg-quick for its kernel backend and does not ship amneziawg-go, so every
# obfuscated tunnel failed there with "awg-quick returned 127". Build a copy of
# android.c that prefers the kernel module when /sys/module/amneziawg exists and
# keeps amneziawg-go as the fallback, as linux.bash does. The submodule is untouched.
set(WG_QUICK_ANDROID_SRC "${CMAKE_CURRENT_SOURCE_DIR}/amneziawg-tools/src/wg-quick/android.c")
set(WG_QUICK_ANDROID_OUT "${CMAKE_CURRENT_BINARY_DIR}/wg-quick-android.c")
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS "${WG_QUICK_ANDROID_SRC}")
file(READ "${WG_QUICK_ANDROID_SRC}" WG_QUICK_ANDROID)
set(WG_QUICK_USERSPACE_IF "\tif (is_awg_on)\n\t\tcmd(\"amneziawg-go %s\", iface);")
set(WG_QUICK_KERNEL_FIRST_IF "\tif (is_awg_on && access(\"/sys/module/amneziawg\", F_OK))\n\t\tcmd(\"amneziawg-go %s\", iface);")
string(FIND "${WG_QUICK_ANDROID}" "${WG_QUICK_USERSPACE_IF}" WG_QUICK_IF_POS)
if (WG_QUICK_IF_POS EQUAL -1)
    message(FATAL_ERROR "add_if() in ${WG_QUICK_ANDROID_SRC} changed; update the kernel-first patch in tools/CMakeLists.txt")
endif()
string(REPLACE "${WG_QUICK_USERSPACE_IF}" "${WG_QUICK_KERNEL_FIRST_IF}" WG_QUICK_ANDROID "${WG_QUICK_ANDROID}")
file(WRITE "${WG_QUICK_ANDROID_OUT}" "${WG_QUICK_ANDROID}")

add_executable(libwg-quick.so "${WG_QUICK_ANDROID_OUT}" ndk-compat/compat.c)
target_compile_options(libwg-quick.so PUBLIC -std=gnu11 -include ${CMAKE_CURRENT_SOURCE_DIR}/ndk-compat/compat.h -DAWG_PACKAGE_NAME=\"${ANDROID_PACKAGE_NAME}\")
target_link_libraries(libwg-quick.so -ldl)

file(GLOB WG_SOURCES amneziawg-tools/src/*.c ndk-compat/compat.c)
add_executable(libwg.so ${WG_SOURCES})
target_include_directories(libwg.so PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/amneziawg-tools/src/uapi/linux/" "${CMAKE_CURRENT_SOURCE_DIR}/amneziawg-tools/src/")
target_compile_options(libwg.so PUBLIC -std=gnu11 -include ${CMAKE_CURRENT_SOURCE_DIR}/ndk-compat/compat.h -DRUNSTATEDIR=\"/data/data/${ANDROID_PACKAGE_NAME}/cache\")

add_custom_target(libwg-go.so WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/libwg-go" COMMENT "Building amneziawg-go" VERBATIM COMMAND "${ANDROID_HOST_PREBUILTS}/bin/make"
    ANDROID_ARCH_NAME=${ANDROID_ARCH_NAME}
    ANDROID_PACKAGE_NAME=${ANDROID_PACKAGE_NAME}
    GRADLE_USER_HOME=${GRADLE_USER_HOME}
    CC=${CMAKE_C_COMPILER}
    CFLAGS=${CMAKE_C_FLAGS}
    LDFLAGS=${CMAKE_SHARED_LINKER_FLAGS}
    SYSROOT=${CMAKE_SYSROOT}
    TARGET=${CMAKE_C_COMPILER_TARGET}
    DESTDIR=${CMAKE_LIBRARY_OUTPUT_DIRECTORY}
    BUILDDIR=${CMAKE_LIBRARY_OUTPUT_DIRECTORY}/../generated-src
)

# Strip unwanted ELF sections to prevent DT_FLAGS_1 warnings on old Android versions
file(GLOB ELF_CLEANER_SOURCES elf-cleaner/*.c elf-cleaner/*.cpp)
add_custom_target(elf-cleaner COMMENT "Building elf-cleaner" VERBATIM COMMAND cc
        -O2 -DPACKAGE_NAME="elf-cleaner" -DPACKAGE_VERSION="" -DCOPYRIGHT=""
        -o "${CMAKE_CURRENT_BINARY_DIR}/elf-cleaner" ${ELF_CLEANER_SOURCES}
)
add_custom_command(TARGET libwg.so POST_BUILD VERBATIM COMMAND "${CMAKE_CURRENT_BINARY_DIR}/elf-cleaner"
        --api-level "${ANDROID_NATIVE_API_LEVEL}" "$<TARGET_FILE:libwg.so>")
add_dependencies(libwg.so elf-cleaner)
add_custom_command(TARGET libwg-quick.so POST_BUILD VERBATIM COMMAND "${CMAKE_CURRENT_BINARY_DIR}/elf-cleaner"
        --api-level "${ANDROID_NATIVE_API_LEVEL}" "$<TARGET_FILE:libwg-quick.so>")
add_dependencies(libwg-quick.so elf-cleaner)
