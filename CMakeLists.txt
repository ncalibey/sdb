cmake_minimum_required(VERSION 3.19)

project("sdb" LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 17)

# libedit doesn't supply a CMake module to allow us to use `find_package` and
# `target_link_libraries`, so instead we use `pkgconfig` for locating it.
find_package(PkgConfig REQUIRED)
pkg_check_modules(libedit REQUIRED IMPORTED_TARGET libedit)

include(CTest)

add_subdirectory("src")
add_subdirectory("tools")

if(BUILD_TESTING)
    find_package(Catch2 CONFIG REQUIRED)
    add_subdirectory("test")
endif()