cmake_minimum_required(VERSION 3.22)
project(ResampleKicks VERSION 1.0.0 LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
if(MSVC)
    add_compile_options(/utf-8 /bigobj)
endif()
option(RK_ENGINE_ONLY "Build only portable engine and tests, without JUCE" OFF)
option(RK_NATIVE_TESTS "Build a JUCE host that probes the actual VST3" ON)
include(CTest)
# GitHub web uploads may place the files directly next to CMakeLists.txt.
# Use a complete flat upload first. Otherwise accept the original layout.
set(RK_ROOT "${CMAKE_CURRENT_SOURCE_DIR}")
set(RK_SRC "${RK_ROOT}/Source")
set(RK_TESTS "${RK_ROOT}/Tests")
set(RK_ART "${RK_ROOT}/Assets")
if(EXISTS "${RK_ROOT}/Engine.cpp" AND EXISTS "${RK_ROOT}/Analysis.cpp")
    set(RK_SRC "${RK_ROOT}")
endif()
if(EXISTS "${RK_ROOT}/EngineTests.cpp" AND EXISTS "${RK_ROOT}/Fixture.h")
    set(RK_TESTS "${RK_ROOT}")
endif()
if(EXISTS "${RK_ROOT}/Panel.png")
    set(RK_ART "${RK_ROOT}")
endif()

# Check all selected inputs before building JUCE. Report all missing paths at once.
set(RK_INPUTS "${RK_SRC}/Engine.cpp" "${RK_SRC}/Analysis.cpp" "${RK_SRC}/Engine.h")
if(BUILD_TESTING)
    list(APPEND RK_INPUTS "${RK_TESTS}/EngineTests.cpp" "${RK_TESTS}/Fixture.h")
endif()
if(NOT RK_ENGINE_ONLY)
    list(APPEND RK_INPUTS "${RK_SRC}/Processor.cpp" "${RK_SRC}/Processor.h"
        "${RK_SRC}/Editor.cpp" "${RK_SRC}/Scene.h" "${RK_ART}/Panel.png")
    if(BUILD_TESTING AND RK_NATIVE_TESTS)
        list(APPEND RK_INPUTS "${RK_TESTS}/NativeTests.cpp")
    endif()
endif()
set(RK_MISSING "")
foreach(RK_FILE IN LISTS RK_INPUTS)
    if(NOT EXISTS "${RK_FILE}")
        string(APPEND RK_MISSING "\n  ${RK_FILE}")
    endif()
endforeach()
if(RK_MISSING)
    message(FATAL_ERROR "Faltan archivos del proyecto:${RK_MISSING}\nSube todos los archivos de la reparacion junto a CMakeLists.txt.")
endif()
message(STATUS "Resample Kicks: archivos necesarios encontrados en ${RK_ROOT}")

find_package(Threads REQUIRED)
add_library(rkengine STATIC "${RK_SRC}/Engine.cpp" "${RK_SRC}/Analysis.cpp")
target_include_directories(rkengine PUBLIC "${RK_SRC}")
target_link_libraries(rkengine PUBLIC Threads::Threads)
if(BUILD_TESTING)
    add_executable(EngineTests "${RK_TESTS}/EngineTests.cpp")
    target_link_libraries(EngineTests PRIVATE rkengine)
    add_test(NAME portable_engine COMMAND EngineTests)
endif()
if(RK_ENGINE_ONLY)
    return()
endif()

include(FetchContent)
FetchContent_Declare(JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 8.0.12
    GIT_SHALLOW TRUE
    GIT_PROGRESS FALSE)
FetchContent_MakeAvailable(JUCE)
juce_add_binary_data(RKArtwork SOURCES "${RK_ART}/Panel.png")
juce_add_plugin(ResampleKicks
    COMPANY_NAME "Resample Kicks"
    BUNDLE_ID "audio.resamplekicks.rk01"
    PLUGIN_MANUFACTURER_CODE Rsmp
    PLUGIN_CODE Rkxs
    FORMATS VST3
    PRODUCT_NAME "Resample Kicks"
    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
    VST3_CATEGORIES Instrument Drum Sampler)

function(rk_sources target)
    target_sources(${target} PRIVATE "${RK_SRC}/Processor.cpp" "${RK_SRC}/Editor.cpp")
    target_compile_definitions(${target} PUBLIC
        JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_USE_MP3AUDIOFORMAT=1
        JUCE_VST3_CAN_REPLACE_VST2=0 JUCE_USE_FLAC=1)
    target_link_libraries(${target} PRIVATE rkengine RKArtwork
        juce::juce_audio_processors juce::juce_audio_formats
        PUBLIC juce::juce_recommended_config_flags)
endfunction()
rk_sources(ResampleKicks)
if(BUILD_TESTING AND RK_NATIVE_TESTS)
    juce_add_console_app(RKProbe PRODUCT_NAME "RKProbe")
    rk_sources(RKProbe)
    target_sources(RKProbe PRIVATE "${RK_TESTS}/NativeTests.cpp")
    target_compile_definitions(RKProbe PRIVATE JUCE_PLUGINHOST_VST3=1)
    add_dependencies(RKProbe ResampleKicks_VST3)
    add_test(NAME native_vst3 COMMAND RKProbe
        "${CMAKE_CURRENT_BINARY_DIR}/ResampleKicks_artefacts/$<CONFIG>/VST3/Resample Kicks.vst3")
    set_tests_properties(native_vst3 PROPERTIES TIMEOUT 120)
endif()
