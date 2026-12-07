# xenia-core: the loose .h/.cc files directly under src/xenia/ (emulator,
# kernel_state, etc.) that aren't part of any specific submodule.
add_library(xenia-core STATIC)
file(GLOB _core_sources CONFIGURE_DEPENDS
  "${CMAKE_CURRENT_SOURCE_DIR}/*.h"
  "${CMAKE_CURRENT_SOURCE_DIR}/*.cc"
)
list(APPEND _core_sources
  "${CMAKE_CURRENT_SOURCE_DIR}/guest_ram_opaque_fd.h"
  "${CMAKE_CURRENT_SOURCE_DIR}/guest_ram_opaque_fd.cc"
)
list(REMOVE_DUPLICATES _core_sources)
target_sources(xenia-core PRIVATE ${_core_sources})
target_include_directories(xenia-core PRIVATE
  ${PROJECT_SOURCE_DIR}/third_party/Vulkan-Headers/include
)
target_link_libraries(xenia-core PUBLIC fmt lz4 xxhash xenia-base)
xe_target_defaults(xenia-core)

add_subdirectory(base)
add_subdirectory(cpu)
add_subdirectory(cpu/backend/a64)
add_subdirectory(apu)
add_subdirectory(apu/nop)
add_subdirectory(gpu)
add_subdirectory(gpu/null)
add_subdirectory(gpu/vulkan)
add_subdirectory(hid)
add_subdirectory(hid/nop)
add_subdirectory(hid/portal)
add_subdirectory(kernel)
add_subdirectory(patcher)
add_subdirectory(ui)
add_subdirectory(ui/vulkan)
add_subdirectory(vfs)
