cmake_minimum_required (VERSION 2.6)
project (jpeg-compressor)

include_directories("${PROJECT_BINARY_DIR}")

add_library(jpge STATIC jpge.cpp jpgd.cpp)
install (TARGETS jpge DESTINATION lib)
install (FILES jpge.h jpgd.h DESTINATION include)
