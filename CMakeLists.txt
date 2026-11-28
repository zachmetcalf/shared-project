# Copyright (c) 2026-2027 Zach Metcalf. All Rights Reserved.

cmake_minimum_required(VERSION 4.4)

project(shared_project LANGUAGES CXX VERSION 0.1.0)

enable_testing()

set(3RDPARTY_DIRECTORY ${PROJECT_SOURCE_DIR}/../3rdparty CACHE PATH "3rdparty directory")
set(SHARED_DIRECTORY ${PROJECT_SOURCE_DIR}/../shared CACHE PATH "shared directory")
set(SHARED_PROJECT_DIRECTORY ${PROJECT_SOURCE_DIR} CACHE PATH "shared-project directory")

set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} ${SHARED_DIRECTORY}/scripts/cmake)
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} ${SHARED_PROJECT_DIRECTORY}/scripts/cmake)

include(shared_macros)
include(tools/sccache)
include(tools/shaders)

shared_enable_sccache()

shared_message("configuring shared-project...")

add_subdirectory(${SHARED_DIRECTORY} shared)
get_directory_property(shared_VERSION DIRECTORY ${SHARED_DIRECTORY} DEFINITION shared_VERSION)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(BUILD_SHARED_PROJECT_TESTS ON CACHE BOOL "build shared-project tests?")

shared_configure()

shared_message("configuring projects...")

if (${BUILD_SHARED_PROJECT_TESTS})
	shared_message("configuring tests...")
endif()

shared_message("configuring reports...")

shared_report_coverage_generate("${CMAKE_BINARY_DIR}/reports/coverage.txt")
