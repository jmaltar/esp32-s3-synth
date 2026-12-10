# The engine. By default the submodule; another checkout of it can be given
# with idf.py -D SYNTH_DIR=<path>.
set(SYNTH_DIR ${CMAKE_CURRENT_LIST_DIR}/../synth CACHE PATH "Directory of the synth engine")

idf_component_register(
    SRCS
        "main.cpp"
        "${SYNTH_DIR}/adsr.cpp"
        "${SYNTH_DIR}/oscillator.cpp"
        "${SYNTH_DIR}/voice.cpp"
    INCLUDE_DIRS
        "."
        "${SYNTH_DIR}"
    PRIV_REQUIRES
        espressif__tinyusb
        driver
        usb
)

target_compile_definitions(${COMPONENT_LIB} PRIVATE SYNTH_N_VOICES=9)

# The engine is ISO C++20; compiler extensions are switched off. ESP-IDF
# passes -std=gnu++2b to every C++ file, and the option given here comes after
# it on the command line, so it is the one that counts.
target_compile_options(${COMPONENT_LIB} PRIVATE $<$<COMPILE_LANGUAGE:CXX>:-std=c++20>)

# Expose main/'s directory to TinyUSB so it can find tusb_config.h during its own compilation
idf_component_get_property(tusb_lib espressif__tinyusb COMPONENT_LIB)
target_include_directories(${tusb_lib} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR})
