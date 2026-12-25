cmake_minimum_required(VERSION 3.28)

project(graphicschips LANGUAGES CXX CUDA)

set(CMAKE_CXX_STANDARD 20)

set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set(CMAKE_CUDA_STANDARD 17)

set(CMAKE_CUDA_STANDARD_REQUIRED ON)

set(CMAKE_CUDA_EXTENSIONS OFF)

set(CMAKE_CUDA_ARCHITECTURES 75 CACHE STRING "Architecture Turing" FORCE)

set(SOURCE
    graphichips.cpp
    graphichips.cu
)

add_library(wgpu_native STATIC IMPORTED GLOBAL)

set_target_properties(wgpu_native PROPERTIES
    INTERFACE_INCLUDE_DIRECTORIES "${CMAKE_CURRENT_SOURCE_DIR}/../lib/extern/wgpu-native/include"
    IMPORTED_LOCATION "${CMAKE_CURRENT_SOURCE_DIR}/../lib/extern/wgpu-native/lib/libwgpu_native.a"
)

find_package(CUDAToolkit REQUIRED)

find_package(OpenColorIO CONFIG REQUIRED)

find_package(OpenImageIO CONFIG REQUIRED)

find_package(OpenVDB CONFIG REQUIRED)

find_path(NANO_VDB NAMES nanovdb/NanoVDB.h PATH_SUFFIXES nanovdb CONFIG REQUIRED)

find_package(Alembic CONFIG REQUIRED)

find_package(fastgltf CONFIG REQUIRED)

find_package(Ktx REQUIRED)

find_package(spirv_cross_core CONFIG REQUIRED)

find_package(spirv_cross_glsl CONFIG REQUIRED)

add_library(${PROJECT_NAME} STATIC ${SOURCE})

target_link_libraries(${PROJECT_NAME} PRIVATE CUDA::cudart)

target_link_libraries(${PROJECT_NAME} PRIVATE wgpu_native m pthread dl)

target_link_libraries(${PROJECT_NAME} PRIVATE OpenColorIO::OpenColorIO)

target_link_libraries(${PROJECT_NAME} PRIVATE OpenImageIO::OpenImageIO)

target_link_libraries(${PROJECT_NAME} PRIVATE OpenVDB::openvdb)

target_link_libraries(${PROJECT_NAME} PRIVATE Alembic::Alembic)

target_link_libraries(${PROJECT_NAME} PRIVATE fastgltf::fastgltf)

target_link_libraries(${PROJECT_NAME} PRIVATE KTX::ktx)

target_link_libraries(${PROJECT_NAME} PRIVATE spirv-cross-core)

target_link_libraries(${PROJECT_NAME} PRIVATE spirv-cross-glsl)

target_include_directories(${PROJECT_NAME} PRIVATE ${NANO_VDB})

target_include_directories(${PROJECT_NAME} PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/../include")

target_include_directories(${PROJECT_NAME} PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/../include/GraphicsChips")

target_compile_definitions(${PROJECT_NAME} PRIVATE NANOVDB_USE_CUDA)

target_compile_options(${PROJECT_NAME} PRIVATE 
    $<$<COMPILE_LANGUAGE:CXX>:-Wall;-Wextra;-Werror;-Wno-unused-parameter>
    $<$<COMPILE_LANGUAGE:CUDA>:-Xcompiler=-Wall,-Wextra,-Werror,-Wno-unused-parameter>    
)