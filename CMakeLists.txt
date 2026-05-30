cmake_minimum_required(VERSION 3.12)
project(asteroid_mining_easy3d)

set(CMAKE_SKIP_BUILD_RPATH FALSE)
set(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)
set(CMAKE_INSTALL_RPATH "$ORIGIN/../lib")

find_package(asteroid_mining REQUIRED COMPONENTS asteroid_mining_model)
find_package(Easy3D REQUIRED COMPONENTS algo renderer util viewer)

include_directories(include)

###############################################################################
# Build executable
###############################################################################

add_executable(${PROJECT_NAME}_main src/view.cpp src/main.cpp)
target_link_libraries(${PROJECT_NAME}_main PUBLIC
    asteroid_mining::asteroid_mining_model
    easy3d::algo
    easy3d::renderer
    easy3d::viewer
    easy3d::util
)
target_include_directories(${PROJECT_NAME}_main PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
)

###############################################################################
# Install everything
###############################################################################

install(TARGETS ${PROJECT_NAME}_main
    RUNTIME DESTINATION lib/${PROJECT_NAME}
)
