cmake_minimum_required(VERSION 3.22)

# Enforce CMP0091 so static MSVC runtime (/MT) propagates to all JUCE subtargets for Wine 9.0
set(CMAKE_POLICY_DEFAULT_CMP0091 NEW)
if(MSVC)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

project(VelvetGlitch VERSION 1.0.0 LANGUAGES CXX C)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Linux (Ubuntu 22.04+ / 24.04): avoid symbol collisions and GLIBCXX mismatches
if(UNIX AND NOT APPLE)
    add_compile_options(-fvisibility=hidden -fvisibility-inlines-hidden)
    add_link_options(-static-libgcc -static-libstdc++)
endif()

include(FetchContent)
# JUCE 7.0.12 uses stable GDI/Software rendering on Windows (avoids JUCE 8 Direct2D 1.3 / DXGI crashes under Wine)
FetchContent_Declare(
    JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG 7.0.12
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(JUCE)

option(VELVET_ENABLE_CLAP "Build CLAP plugin via clap-juce-extensions" ON)
if(VELVET_ENABLE_CLAP)
    FetchContent_Declare(
        clap-juce-extensions
        GIT_REPOSITORY https://github.com/free-audio/clap-juce-extensions.git
        GIT_TAG main
        GIT_SHALLOW TRUE
        GIT_SUBMODULES_RECURSE TRUE
    )
    FetchContent_MakeAvailable(clap-juce-extensions)
endif()

if(APPLE)
    set(VELVET_FORMATS VST3 AU Standalone)
elseif(UNIX)
    set(VELVET_FORMATS VST3 LV2 Standalone)
else()
    set(VELVET_FORMATS VST3 Standalone)
endif()

# Optional VST2 build (Steinberg discontinued the VST2 SDK in 2018, so it cannot be bundled).
# Place VST2 SDK headers at ./vst2_sdk/pluginterfaces/vst2.x/aeffectx.h (or pass -DVST2_SDK_PATH=...)
set(VST2_SDK_PATH "${CMAKE_CURRENT_SOURCE_DIR}/vst2_sdk" CACHE PATH "Path to Steinberg VST2 SDK")
if(EXISTS "${VST2_SDK_PATH}/pluginterfaces/vst2.x/aeffectx.h")
    juce_set_vst2_sdk_path("${VST2_SDK_PATH}")
    list(APPEND VELVET_FORMATS VST)
    message(STATUS "VST2 SDK found at ${VST2_SDK_PATH}: enabling VST2 build")
else()
    message(STATUS "VST2 SDK not found (skipping VST2). Building: ${VELVET_FORMATS}")
endif()

juce_add_plugin(VelvetGlitch
    COMPANY_NAME "VelvetAudio"
    BUNDLE_ID "com.velvetaudio.velvetglitch"
    PLUGIN_MANUFACTURER_CODE VlvA
    PLUGIN_CODE Vg01
    FORMATS ${VELVET_FORMATS}
    PRODUCT_NAME "Velvet Glitch"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
    VST3_CATEGORIES Fx Modulation Filter Reverb
    AU_MAIN_TYPE kAudioUnitType_Effect
    LV2URI "https://velvetaudio.local/plugins/velvet-glitch"
)

if(VELVET_ENABLE_CLAP)
    clap_juce_extensions_plugin(
        TARGET VelvetGlitch
        CLAP_ID "com.velvetaudio.velvetglitch"
        CLAP_FEATURES audio-effect stereo mono modulation filter reverb
    )
endif()

target_sources(VelvetGlitch PRIVATE
    Source/PluginProcessor.h
    Source/PluginProcessor.cpp
    Source/PluginEditor.h
    Source/PluginEditor.cpp
)

target_compile_definitions(VelvetGlitch PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0
)

target_link_libraries(VelvetGlitch PRIVATE
    juce::juce_audio_utils
    juce::juce_dsp
PUBLIC
    juce::juce_recommended_config_flags
    juce::juce_recommended_warning_flags
)
