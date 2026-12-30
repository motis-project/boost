cmake_minimum_required(VERSION 3.17)
project(boost)

include(cmake/pkg.cmake)

add_library(boost INTERFACE)
target_include_directories(boost SYSTEM INTERFACE .)
target_compile_definitions(boost INTERFACE
    BOOST_BIND_GLOBAL_PLACEHOLDERS=1
    BOOST_ALL_NO_LIB=1
)

# Registers fiber/coroutine stacks with valgrind so memcheck tracks stack
# switches instead of flooding uninitialised-value false positives. Must be
# defined globally: it adds a member to boost::context::stack_context.
option(BOOST_VALGRIND "define BOOST_USE_VALGRIND (needs valgrind/valgrind.h)" OFF)
if (BOOST_VALGRIND)
    target_compile_definitions(boost INTERFACE BOOST_USE_VALGRIND=1)
endif()
if (WIN32)
    target_compile_definitions(boost INTERFACE
        BOOST_THREAD_BUILD_LIB=1
        BOOST_THREAD_WIN32=1
        WIN32_LEAN_AND_MEAN=1
    )
endif()

add_library(Boost::assert ALIAS boost)
add_library(Boost::config ALIAS boost)
add_library(Boost::core ALIAS boost)
add_library(Boost::intrusive ALIAS boost)
add_library(Boost::predef ALIAS boost)
add_library(Boost::smart_ptr ALIAS boost)
add_library(Boost::algorithm ALIAS boost)
add_library(Boost::format ALIAS boost)
add_library(Boost::mp11 ALIAS boost)
add_library(Boost::pool ALIAS boost)

# these libraries don't compile with this generic config
set(disabled-libs
    context
    fiber
    graph_parallel
    locale
    log
    math
    metaparse
    mpi
    mpl
    python
    spirit
    stacktrace
)

set(manual-libs
    context
    fiber
    atomic
    filesystem
    stacktrace
)

file(GLOB libs RELATIVE ${CMAKE_CURRENT_SOURCE_DIR}/libs ${CMAKE_CURRENT_SOURCE_DIR}/libs/*)
list(REMOVE_ITEM libs ".DS_Store")
list(REMOVE_ITEM libs ${disabled-libs})
list(REMOVE_ITEM libs ${manual-libs})

foreach(lib ${libs})
    file(GLOB_RECURSE boost-${lib}-files ${CMAKE_CURRENT_SOURCE_DIR}/libs/${lib}/src/**.cpp)

    if (WIN32)
        file(GLOB unwanted-system-specific
            ${CMAKE_CURRENT_SOURCE_DIR}/libs/${lib}/src/pthread/*.cpp
            ${CMAKE_CURRENT_SOURCE_DIR}/libs/${lib}/src/posix/*.cpp
        )
    else()
        file(GLOB unwanted-system-specific
            ${CMAKE_CURRENT_SOURCE_DIR}/libs/${lib}/src/win32/*.cpp
            ${CMAKE_CURRENT_SOURCE_DIR}/libs/${lib}/src/windows/*.cpp
        )
    endif()

    file(GLOB unwanted
        ${CMAKE_CURRENT_SOURCE_DIR}/libs/${lib}/*/bzip2.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/libs/${lib}/*/lzma.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/libs/${lib}/*/zstd.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/libs/${lib}/src/gregorian/greg_weekday.cpp
        ${CMAKE_CURRENT_SOURCE_DIR}/libs/${lib}/src/gregorian/date_generators.cpp
    )
    list(LENGTH unwanted unwanted-length)
    if (unwanted-length)
        list(REMOVE_ITEM boost-${lib}-files ${unwanted})
    endif()
    if (unwanted-system-specific)
        list(REMOVE_ITEM boost-${lib}-files ${unwanted-system-specific})
    endif()
    add_library(boost-${lib} ${boost-${lib}-files})
    target_link_libraries(boost-${lib} boost)
    target_compile_features(boost-${lib} PUBLIC cxx_std_17)
    if (MSVC)
        target_compile_options(boost-${lib} PRIVATE /w)
    else()
        target_compile_options(boost-${lib} PRIVATE -w)
    endif()
endforeach()

foreach(lib ${manual-libs})
    add_subdirectory(libs/${lib})
endforeach()

target_link_libraries(boost-iostreams zlibstatic)
target_link_libraries(boost-json boost-charconv)
target_compile_features(boost-url PUBLIC cxx_constexpr)
target_compile_features(boost-json PUBLIC cxx_constexpr)

if (MSVC)
  target_compile_definitions(boost INTERFACE BOOST_ASIO_HAS_ALIGNOF=1)
  target_compile_definitions(boost-cobalt PUBLIC _WIN32_WINNT=0x0601)
  target_compile_features(boost-cobalt PUBLIC cxx_std_23)
endif()
