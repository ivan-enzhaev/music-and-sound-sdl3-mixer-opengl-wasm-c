set(CMAKE_BUILD_TYPE "Debug")

cmake_minimum_required(VERSION 3.21)
project(music-and-sound-sdl3-mixer-opengl-wasm-c)

# Set the C standard
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)

set(SDL3_DIR "C:/libs/SDL3-devel-3.4.10-wasm/lib/cmake/SDL3")
set(SDL3_mixer_DIR "C:/libs/SDL3_mixer-devel-3.2.4-wasm/lib/cmake/SDL3_mixer")

find_package(SDL3 REQUIRED)
find_package(SDL3_mixer REQUIRED)

add_executable(app)

# Add source code to the project
target_sources(app
    PRIVATE
    src/main.c
)

# Emscripten Linker Options for WebGL 2.0 / OpenGL ES 3.0
target_link_options(app PRIVATE 
    "-sUSE_SDL=0"
    "-sMAX_WEBGL_VERSION=2"
    "-sMIN_WEBGL_VERSION=2"
    "-sFULL_ES3=1"
    "-sALLOW_MEMORY_GROWTH=1"
    "SHELL:--embed-file ${CMAKE_CURRENT_SOURCE_DIR}/assets@/assets"
)

target_link_libraries(app PRIVATE SDL3_mixer::SDL3_mixer SDL3::SDL3)
