cmake_minimum_required(VERSION 4.0.0)
project(Workbench VERSION 0.1.0)

include(CTest)
enable_testing()

add_executable(Test ./src/main.cpp)

set_property(TARGET Test PROPERTY CXX_STANDARD 17)