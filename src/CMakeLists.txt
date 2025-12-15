add_library(libsdb libsdb.cpp)
# It's best practice to use namespaced library targets in CMake, as it can result
# in more understandable errors if we make mistakes.
add_library(sdb::libsdb ALIAS libsdb)

set_target_properties(
        libsdb
        # By default CMake prefixes libraries with `lib`, so we call this `sdb`
        # so that it will end up as `libsdb` instead of `liblibsdb`.
        PROPERTIES OUTPUT_NAME sdb
)

target_compile_features(libsdb PUBLIC cxx_std_17)

target_include_directories( libsdb
        PUBLIC
            # For when users are using an installed version.
            $<INSTALL_INTERFACE:include>
            # For when users are using a version in the build tree (e.g. linking).
            $<BUILD_INTERFACE:${CMAKE_SOURCE_DIR}/include>
        # We don't want targets to transitively add this to their `include`
        # directories.
        PRIVATE
            ${CMAKE_SOURCE_DIR}/src/include
)

# Store information about the library target in a format that can later
# be saved to disk to provide consumers with info about how to use the
# library and where it is installed:
include(GNUInstallDirs)
install(TARGETS libsdb
        EXPORT sdb-targets
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
        RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
        INCLUDES DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

# Install the public headers:
install(
        DIRECTORY ${PROJECT_SOURCE_DIR}/include/
        DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)

# Make `libsdb` importable by other CMake projects.
install(
        EXPORT sdb-targets
        FILE sdb-config.cmake
        NAMESPACE sdb::
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/sdb
)