include(FetchContent)

# Fetch gtest
FetchContent_Declare(
    googletest
    URL https://github.com/google/googletest/archive/refs/tags/v1.15.0.tar.gz
)
set(INSTALL_GTEST OFF CACHE BOOL "" FORCE)
set(BUILD_GMOCK ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

set(UNIT_SOURCES
    net/server.cpp
)

add_executable(unit_tests ${UNIT_SOURCES})

target_link_libraries(unit_tests PRIVATE
    coverage
    core
    warnings
    gtest
    gtest_main
    gmock
)

include(GoogleTest)

gtest_discover_tests(unit_tests
    PROPERTIES LABELS "unit"
)

# --- VALGRIND ---
if(USE_VALGRIND)
    find_program(VALGRIND_BIN NAMES valgrind)

    if(VALGRIND_BIN)
        set(VALGRIND_OPTS
            --leak-check=full
            --show-leak-kinds=all
            --track-origins=yes
            --error-exitcode=1
            --suppressions=${CMAKE_CURRENT_SOURCE_DIR}/valgrind.supp
        )

        add_custom_target(valgrind-unit
            COMMAND ${VALGRIND_BIN} ${VALGRIND_OPTS} $<TARGET_FILE:unit_tests>
            DEPENDS unit_tests
            WORKING_DIRECTORY ${CMAKE_BINARY_DIR}
            COMMENT "Running unit tests with Valgrind..."
        )
    else()
        message(WARNING "valgrind is not found: ${VALGRIND_BIN}")
    endif()
endif()
