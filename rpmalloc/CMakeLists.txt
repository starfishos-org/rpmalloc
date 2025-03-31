

add_library(rpmalloc-shared SHARED rpmalloc.c)
add_library(rpmalloc-static STATIC rpmalloc.c)

# target_link_libraries(rpmalloc)

target_include_directories(rpmalloc-shared PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_include_directories(rpmalloc-static PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})

target_compile_definitions(rpmalloc-shared PRIVATE ENABLE_DYNAMIC_LINK=1)
target_compile_definitions(rpmalloc-static PRIVATE ENABLE_DYNAMIC_LINK=0)

target_compile_options(rpmalloc-shared PRIVATE -fPIE -fPIC)

message(STATUS "OS: ${OS}")

target_compile_definitions(rpmalloc-shared PRIVATE "_${OS}_")
target_compile_definitions(rpmalloc-static PRIVATE "_${OS}_")

add_custom_target(rpmalloc-copy-data
    COMMAND rsync -a ${CMAKE_CURRENT_BINARY_DIR}/librpmalloc-shared.so ${build_ramdisk_dir}/librpmalloc-shared.so
)

add_dependencies(rpmalloc-copy-data rpmalloc-shared)
add_dependencies(ramdisk rpmalloc-copy-data)
