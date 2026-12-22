# This module is included by the Bok root build.
set(sources
    parse_spice/device.cpp
    parse_spice/factory.cpp
    parse_spice/netlist.cpp
    parse_spice/parameter.cpp
    parse_spice/subckt.cpp
    parse_spice/tokens/command.cpp
    parse_spice/tokens/line_comment.cpp
    parse_spice/tokens/node.cpp
    parse_spice/tokens/number.cpp
    parse_spice/tokens/symbol.cpp
)
add_library(bok_parse_spice STATIC ${sources})
target_include_directories(bok_parse_spice PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_parse_spice PUBLIC bok_parse bok_common)

if(BUILD_TESTING)
    set(test_sources)
    if(test_sources)
        add_executable(bok_parse_spice_test ${test_sources})
        target_include_directories(bok_parse_spice_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_parse_spice_test PRIVATE bok_parse_spice bok_parse bok_common GTest::gtest_main)
        add_test(NAME parse_spice COMMAND bok_parse_spice_test)
    endif()
endif()
