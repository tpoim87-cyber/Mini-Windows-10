cmake_minimum_required(VERSION 3.22.1)

# set by app/build.gradle
add_compile_definitions("WINLATOR_APP_ID=\"${WINLATOR_APP_ID}\"")

add_subdirectory(winlator)
add_subdirectory(vortekrenderer)
add_subdirectory(virglrenderer)
add_subdirectory(midihandler)
if(ANDROID_ABI STREQUAL "arm64-v8a")
    add_subdirectory(libadrenotools)
endif()
add_subdirectory(gladiorenderer)