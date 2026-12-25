# test_WhisperUiCpp: unit tests (whisper_tests) and the debug-only UI snapshot tool (whisper_ui_capture).
# The application lives in a SIBLING repository (src_WhisperUiCpp); documentation in doc_WhisperUiCpp.
# Nothing is nested; override the paths with the cache variables.
#
#   cmake -S test_WhisperUiCpp -B build -G Ninja && cmake --build build && ctest --test-dir build
#
# Before the first configure, src_WhisperUiCpp needs its submodules and its sibling engines:
#   git -C ../src_WhisperUiCpp submodule update --init --recursive
#       (whisper.cpp, soxr, first_party/audio_engine -> + its libusb, assets/fonts)
#   siblings of src_WhisperUiCpp: ../src_VkCanvasLbLaw, ../src_VulkanFontEngine (+ its freetype submodule),
#       optionally ../src_VkCompute (override with -DVK_CANVAS_DIR= -DFONT_ENGINE_DIR= -DVKC_DIR=)
# No whisper model is needed by the tests (models are never versioned: <exe>/models/, WHISPER_MODEL_PATH
# or WHISPER_MODEL_DIR at runtime).
cmake_minimum_required(VERSION 3.22)
project(whisper_ui_cpp_tests LANGUAGES C CXX)

set(WUI_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../src_WhisperUiCpp" CACHE PATH
    "Path of the application repository (src_WhisperUiCpp)")
set(WUI_DOC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../doc_WhisperUiCpp" CACHE PATH
    "Path of the documentation repository (doc_WhisperUiCpp); informational, no test needs it")

get_filename_component(WUI_SRC_DIR "${WUI_SRC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
get_filename_component(WUI_DOC_DIR "${WUI_DOC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
if(NOT EXISTS "${WUI_SRC_DIR}/CMakeLists.txt" OR NOT EXISTS "${WUI_SRC_DIR}/core/settings.h")
  message(FATAL_ERROR
    "test_WhisperUiCpp: the application (src_WhisperUiCpp) was not found at '${WUI_SRC_DIR}'.\n"
    "Clone/place src_WhisperUiCpp next to test_WhisperUiCpp, or pass -DWUI_SRC_DIR=/path/to/src_WhisperUiCpp.")
endif()

# The tests were built in the monolith's default build type chain; Debug is the default here, which also
# enables whisper_ui_capture exactly as in the original (it was Debug-only).
if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type" FORCE)
endif()

# The application is built as a subproject: whisper_core, whisper_gui_lib, whisper_destilado, whisper_destilado_cli
# and the engines' targets (vk_canvas_*, app_shell*, ae_*, whisper, soxr). Same target names as the original.
add_subdirectory("${WUI_SRC_DIR}" "${CMAKE_CURRENT_BINARY_DIR}/app")
set(WUI_TESTS_DIR "${CMAKE_CURRENT_SOURCE_DIR}")

# --- whisper_tests (the only ctest of the original) ----------------------------
add_executable(whisper_tests
    ${WUI_TESTS_DIR}/tests/test_main.cpp
    ${WUI_TESTS_DIR}/tests/settings_test.cpp
    ${WUI_TESTS_DIR}/tests/gpu_devices_test.cpp
    ${WUI_TESTS_DIR}/tests/output_format_test.cpp
    ${WUI_TESTS_DIR}/tests/output_paths_test.cpp
    ${WUI_TESTS_DIR}/tests/transcribe_test.cpp
    ${WUI_TESTS_DIR}/tests/event_queue_test.cpp
    ${WUI_TESTS_DIR}/tests/capture_convert_test.cpp
    ${WUI_TESTS_DIR}/tests/file_reader_test.cpp
    ${WUI_TESTS_DIR}/tests/recorder_controller_test.cpp
    ${WUI_SRC_DIR}/gui/recorder_controller.cpp
)
target_link_libraries(whisper_tests PRIVATE whisper_core)
enable_testing()
add_test(NAME whisper_tests COMMAND whisper_tests)

# --- whisper_ui_capture — headless PNG snapshots of every UI state (DEBUG ONLY, Linux) ----------
# Same as the original: not present in Release builds. Reads the same assets/ dir (shaders + font) as the app.
if (NOT WIN32 AND CMAKE_BUILD_TYPE STREQUAL "Debug")
    add_subdirectory(${VK_CANVAS_DIR}/core/capture vk_canvas_capture)

    add_executable(whisper_ui_capture ${WUI_TESTS_DIR}/tools/ui_capture/main.cc)
    add_dependencies(whisper_ui_capture gui_shared_shaders gui_text_shaders gui_shared_compute_shaders gui_shaders)
    target_link_libraries(whisper_ui_capture PRIVATE
        whisper_gui_lib vk_canvas_capture vk_canvas_wayland)

    add_custom_command(TARGET whisper_ui_capture POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E make_directory ${CMAKE_BINARY_DIR}/assets/fonts
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            ${WUI_SRC_DIR}/assets/fonts/newcomputermodern/NewCM10-Book.otf
            ${CMAKE_BINARY_DIR}/assets/fonts/
    )
endif()

# --- Embed builds (-DWHISPER_EMBED_MODEL=ON): the same code-model/linker-layout rules the application applies
# to its own targets (see src_WhisperUiCpp/CMakeLists.txt) must hold for the targets defined here.
if (WHISPER_EMBED_MODEL)
    foreach(_tgt whisper_tests whisper_ui_capture)
        if (TARGET ${_tgt})
            if (NOT APPLE AND (CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64"
                               OR CMAKE_SYSTEM_PROCESSOR MATCHES "aarch64|arm64"))
                target_compile_options(${_tgt} PRIVATE -mcmodel=large)
            endif()
            target_link_options(${_tgt} PRIVATE "-Wl,-T,${CMAKE_BINARY_DIR}/whisper_embed_layout.ld")
        endif()
    endforeach()
endif()
