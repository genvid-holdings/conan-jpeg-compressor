cmake_minimum_required (VERSION 2.6)
project (jpeg-compressor)

include_directories("${PROJECT_BINARY_DIR}")
include("${PROJECT_BINARY_DIR}/conanbuildinfo.cmake")
conan_basic_setup()

if(MSVC)
  ADD_DEFINITIONS(-D_CRT_SECURE_NO_WARNINGS)
endif()
add_library(jpge STATIC jpge.cpp jpgd.cpp)
install (TARGETS jpge DESTINATION lib)
install (FILES jpge.h jpgd.h DESTINATION include)
