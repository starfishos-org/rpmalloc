set(OS ${CMAKE_SYSTEM_NAME})

if(CMAKE_C_COMPILER MATCHES "musl-gcc")
    set(OS CHCORE)
endif()

add_subdirectory(rpmalloc)
