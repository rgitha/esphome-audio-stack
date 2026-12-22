# ESP-IDF 6 builds with GCC 15, which no longer pulls in <stdint.h> through <string>.
# esp-dl 3.3.15 (the version the firmware pins for esp-sr 2.6.0) relies on that in
# dl/dl_define.hpp. Force-include stdint.h into esp-dl's C++ files on IDF >= 6 only.
# Fixed upstream in esp-dl 3.3.16; remove with the esp-sr/esp-dl update.
idf_component_register(REQUIRES espressif__esp-dl)

if(IDF_VERSION_MAJOR GREATER_EQUAL 6)
  idf_component_get_property(esp_dl_lib espressif__esp-dl COMPONENT_LIB)
  target_compile_options(${esp_dl_lib} PRIVATE
                         "$<$<COMPILE_LANGUAGE:CXX>:-include>"
                         "$<$<COMPILE_LANGUAGE:CXX>:stdint.h>")
endif()
