add_library(xenia-gpu-vulkan STATIC)
xe_platform_sources(xenia-gpu-vulkan ${CMAKE_CURRENT_SOURCE_DIR})
get_target_property(_xenia_gpu_vulkan_sources xenia-gpu-vulkan SOURCES)
if(NOT "${CMAKE_CURRENT_SOURCE_DIR}/d24s8_precision_probe.cc" IN_LIST _xenia_gpu_vulkan_sources)
  target_sources(xenia-gpu-vulkan PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/d24s8_precision_probe.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/d24s8_precision_probe.cc"
  )
endif()
# Shaders are not compiled here: the committed SPIR-V bytecode headers under
# gpu/shaders/bytecode/vulkan_spirv/ come from tools/build/gen_android_spirv.py.
target_include_directories(xenia-gpu-vulkan PRIVATE
  ${PROJECT_SOURCE_DIR}/third_party/Vulkan-Headers/include
  ${PROJECT_SOURCE_DIR}/third_party/glslang
)
target_link_libraries(xenia-gpu-vulkan PUBLIC
  fmt glslang-spirv xxhash xenia-base xenia-gpu xenia-ui xenia-ui-vulkan
)
xe_target_defaults(xenia-gpu-vulkan)

