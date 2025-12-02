cmake_minimum_required(VERSION 3.15)
project(concurrent_graph_traversal VERSION 0.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
add_compile_options(-O3 -march=native -pipe)

# main lib + executables
add_library(graph STATIC src/graph.cpp)
target_include_directories(graph PUBLIC ${CMAKE_SOURCE_DIR}/include)

add_executable(bfs_single src/bfs_single.cpp src/main.cpp)
target_link_libraries(bfs_single graph pthread)

add_executable(bfs_mutex src/bfs_mutex.cpp src/main.cpp)
target_link_libraries(bfs_mutex graph pthread)

add_executable(bfs_lockfree src/bfs_lockfree.cpp src/main.cpp)
target_link_libraries(bfs_lockfree graph pthread)

add_executable(gen_graph tools/gen_graph.cpp)
