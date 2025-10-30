cmake_minimum_required(VERSION 3.16)
project(raytracer)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(raytracer src/main.cpp)
target_include_directories(raytracer PUBLIC
                           "${PROJECT_BINARY_DIR}"
                           "${PROJECT_SOURCE_DIR}/src/raymath"
                           )
add_subdirectory(./src/raymath)
target_link_libraries(raytracer PUBLIC raymath)

target_include_directories(raytracer PUBLIC
                           "${PROJECT_BINARY_DIR}"
                           "${PROJECT_SOURCE_DIR}/src/rayimage"
                           )

add_subdirectory(./src/rayimage)
target_link_libraries(raytracer PUBLIC rayimage)

target_include_directories(raytracer PUBLIC
                           "${PROJECT_BINARY_DIR}"
                           "${PROJECT_SOURCE_DIR}/src/lodepng"
                           )

add_subdirectory(./src/lodepng)
target_link_libraries(raytracer PUBLIC lodepng)