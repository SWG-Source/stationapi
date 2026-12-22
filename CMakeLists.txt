# CMake 4 removed pre-3.5 compatibility. Nested projects still request older policies.
if(NOT CMAKE_VERSION VERSION_LESS "4.0" AND NOT DEFINED CMAKE_POLICY_VERSION_MINIMUM)
    set(CMAKE_POLICY_VERSION_MINIMUM 3.5)
endif()

# don't allow in-source project generation
if (${CMAKE_SOURCE_DIR} STREQUAL ${CMAKE_BINARY_DIR})
    message(WARNING "\n\nCMake generation is not allowed within the source directory!\n")
    message(STATUS "Cancelling CMake and cleaning up source tree...")
    execute_process(COMMAND ${CMAKE_COMMAND} -E remove_directory "${CMAKE_BINARY_DIR}/CMakeFiles")
    math(EXPR Crash 0/0)
    message(FATAL_ERROR "CMake should have crashed - this is a failsafe in case the call used to trigger the crash gets fixed.")
endif()

cmake_minimum_required(VERSION 3.2 FATAL_ERROR)

project(stationapi VERSION 1.1)

set(CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")

include(ModernCpp)

set_property(GLOBAL PROPERTY USE_FOLDERS ON)

if (EXISTS "${PROJECT_SOURCE_DIR}/externals/udplibrary/CMakeLists.txt")
    message(STATUS "Detected udplibrary")
    set(HAVE_UDPLIBRARY 1)
else()
    message(FATAL_ERROR "udplibrary required... copy from swg source to the externals directory")
endif()

add_definitions(-DBOOST_ALL_NO_LIB)
set(Boost_USE_MULTITHREADED ON)

# FindBoost can reuse a cached library path even after a package update removes it.
foreach(_lib Boost_PROGRAM_OPTIONS_LIBRARY_RELEASE Boost_PROGRAM_OPTIONS_LIBRARY_DEBUG)
    if(IS_ABSOLUTE "${${_lib}}" AND NOT EXISTS "${${_lib}}")
        unset(${_lib} CACHE)
    endif()
endforeach()

# Prefer static linking on the VM. BoostConfig can find the headers alone.
set(Boost_USE_STATIC_LIBS ON)
find_package(Boost QUIET COMPONENTS program_options)
if(NOT Boost_FOUND OR NOT Boost_PROGRAM_OPTIONS_FOUND)
    message(STATUS "Static Boost.Program_options unavailable, trying shared Boost")
    set(Boost_USE_STATIC_LIBS OFF)
    find_package(Boost REQUIRED COMPONENTS program_options)
endif()

find_package(SQLite3 REQUIRED)

add_subdirectory(externals)
add_subdirectory(src)
add_subdirectory(tests)

install(FILES
    extras/logger.cfg.dist
    DESTINATION etc/stationapi
    RENAME logger.cfg)

install(FILES
    extras/swgchat.cfg.dist
    DESTINATION etc/stationapi
    RENAME swgchat.cfg)

install(FILES
    extras/stationchat.db.dist
    DESTINATION var/stationapi
    RENAME stationchat.db)

install(FILES
    extras/init_database.sql
    DESTINATION share/stationapi)
