# Chip-8 Interpreter
# Author: Nipun Singh
# Year: 2024
#
# Description:
#   This C++ program is a simple Chip-8 interpreter, capable of running Chip-8 programs.
#
# License:
#   MIT License
#
#   Copyright (c) 2024 Nipun Singh
#
#   Permission is hereby granted, free of charge, to any person obtaining a copy
#   of this software and associated documentation files (the "Software"), to deal
#   in the Software without restriction, including without limitation the rights
#   to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
#   copies of the Software, and to permit persons to whom the Software is
#   furnished to do so, subject to the following conditions:
#
#   The above copyright notice and this permission notice shall be included in
#   all copies or substantial portions of the Software.
#
#   THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
#   IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
#   FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
#   AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
#   LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
#   OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
#   THE SOFTWARE.

cmake_minimum_required(VERSION 3.20)
project(Chip-8_Emulator VERSION 1.0.0 LANGUAGES CXX)
  
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(SDL_STATIC ON)
set(SDL_SHARED OFF)
set(APPLE ON)

add_subdirectory(${CMAKE_SOURCE_DIR}/dependency/SDL)

include_directories(${CMAKE_SOURCE_DIR}/dependency/SDL/include)

file(GLOB sources ${CMAKE_SOURCE_DIR}/src/*.cpp)
add_executable(chip8 ${sources})

target_link_libraries(chip8 SDL3-static)


