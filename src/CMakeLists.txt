set(SOURCES
    net/server.cpp
)

add_library(core STATIC
    ${SOURCES}
)

target_include_directories(core PUBLIC
    ${CMAKE_SOURCE_DIR}/include
)

target_link_libraries(core
    PRIVATE third_party
    PRIVATE coverage
    PUBLIC warnings
)
