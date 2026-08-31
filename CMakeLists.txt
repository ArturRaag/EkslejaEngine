cmake_minimum_required(VERSION 3.5.0)
project(eksleja_engine VERSION 1.0.0)

find_package(OpenGL REQUIRED)

add_executable(eksleja_engine 
    src/config.h 
    src/main.cpp 
    src/glad.c
    src/triangle_mesh.cpp
    src/triangle_mesh.h
    )
target_include_directories(eksleja_engine PRIVATE dependencies)

target_link_libraries(eksleja_engine glfw OpenGL::GL)