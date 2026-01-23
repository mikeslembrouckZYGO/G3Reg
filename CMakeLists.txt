cmake_minimum_required(VERSION 3.15)
project(g3reg)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

message("start make g3reg for ROS2")

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O3 ")
set(CMAKE_BUILD_TYPE Release)
set(CMAKE_CXX_STANDARD 17)

# Find ament packages
find_package(ament_cmake REQUIRED)

set(ALL_TARGET_LIBRARIES "")
include(cmake/boost.cmake)
include(cmake/eigen.cmake)
include(cmake/yaml.cmake)
include(cmake/glog.cmake)
include(cmake/pcl.cmake)
include(cmake/openmp.cmake)
include(cmake/gtsam.cmake)
include(cmake/global_definition.cmake)
include(cmake/igraph.cmake)

include_directories(
        ${PROJECT_SOURCE_DIR}/include
)

file(GLOB_RECURSE ALL_SRCS "src/*.c*" "include/*.h*")
list(APPEND ALL_TARGET_LIBRARIES stdc++fs tbb)

add_library(${PROJECT_NAME} SHARED ${ALL_SRCS})

target_include_directories(${PROJECT_NAME} PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/include>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<INSTALL_INTERFACE:include/g3reg>
)

add_subdirectory(Thirdparty/clique_solver)
add_subdirectory(Thirdparty/robot_utils)
add_subdirectory(Thirdparty/fpfh_matcher)
add_subdirectory(Thirdparty/backward-cpp)

target_link_libraries(${PROJECT_NAME} PUBLIC
        ${ALL_TARGET_LIBRARIES}
        CLIQUE_SOLVER::mac_solver
        ROBOT_UTILS::robot_utils
        FPFH_MATCHER::fpfh_matcher
)

message(STATUS "ALL_TARGET_LIBRARIES: ${ALL_TARGET_LIBRARIES}")
add_library(G3REG::${PROJECT_NAME} ALIAS ${PROJECT_NAME})

# ROS2 Installation
install(
  DIRECTORY include/
  DESTINATION include/g3reg
)

# Install thirdparty libraries and add to export
install(TARGETS mac_solver robot_utils fpfh_matcher pmc_package
  EXPORT export_${PROJECT_NAME}
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)

# Install thirdparty headers
install(
  DIRECTORY
    Thirdparty/clique_solver/include/
    Thirdparty/robot_utils/include/
    Thirdparty/fpfh_matcher/include/
    Thirdparty/clique_solver/Thirdparty/pmc/include/
  DESTINATION include/g3reg
)

install(TARGETS ${PROJECT_NAME}
  EXPORT export_${PROJECT_NAME}
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)

install(
  DIRECTORY configs/
  DESTINATION share/${PROJECT_NAME}/configs
)

# Export for downstream packages
ament_export_targets(export_${PROJECT_NAME})
ament_export_dependencies(
  Eigen3
  yaml-cpp
  glog
  PCL
  Boost
  TBB
  igraph
)
ament_export_include_directories(include/g3reg)
ament_export_libraries(${PROJECT_NAME} mac_solver robot_utils fpfh_matcher pmc_package)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()
