cmake_minimum_required(VERSION 3.10)
project(problem_029_malloc_allocator C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

# Optimize for OJ environment
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

add_executable(code src/main.c)

target_compile_options(code PRIVATE -O2 -Wall -Wextra -Werror)

