[![Linux GCC](https://github.com/sintef-ocean/conan-ogre3d/workflows/Linux%20GCC/badge.svg)](https://github.com/sintef-ocean/conan-ogre3d/actions?query=workflow%3A"Linux+GCC")
[![Windows MSVC](https://github.com/sintef-ocean/conan-ogre3d/workflows/Windows%20MSVC/badge.svg)](https://github.com/sintef-ocean/conan-ogre3d/actions?query=workflow%3A"Windows+MSVC")
[![macOS Apple Clang](https://github.com/sintef-ocean/conan-ogre3d/workflows/macOS%20Apple%20Clang/badge.svg)](https://github.com/sintef-ocean/conan-ogre3d/actions?query=workflow%3A"macOS+Apple+Clang")

[Conan.io](https://conan.io) recipe for [Ogre3D](https://www.ogre3d.org).

## How to use this package

1. Add remote to conan's package [remotes](https://docs.conan.io/2/reference/commands/remote.html)

   ```bash
   $ conan remote add sintef https://gitlab.sintef.no/api/v4/projects/22218/packages/conan
   ```

2. Using [*conanfile.txt*](https://docs.conan.io/2/reference/conanfile_txt.html) and *cmake* in your project.

   Add *conanfile.txt*:
   ```
   [requires]
   ogre3d/[~14.6.0]@sintef/stable

   [options]
   ogre3d:with_sdl=True
   ogre3d:install_samples=True

   [tool_requires]
   cmake/[>=3.25.0]

   [layout]
   cmake_layout

   [generators]
   CMakeDeps
   CMakeToolchain
   VirtualBuildEnv

   ```
   Insert into your *CMakeLists.txt* something like the following lines:
   ```cmake
   cmake_minimum_required(VERSION 3.15)
   project(TheProject CXX)

   find_package(Ogre3D REQUIRED)

   add_executable(the_executor code.cpp)
   target_link_libraries(the_executor Ogre3D::Ogre3D)
   ```
   Install and build e.g. a Release configuration (linux):
   ```bash
   $ conan install . -s build_type=Release -pr:b=default
   $ source build/Release/generators/conanbuild.sh
   $ cmake --preset conan-release
   $ cmake --build build/Release
   $ source build/Release/generators/deactivate_conanbuild.sh
   ```

## Package components

We have added support for component targets [EXPERIMENTAL]:

 - `Ogre3D::Ogre3D` - Depends on all components below
 - `Ogre3D::Components` - All built component libraries, including core libraries
 - `Ogre3D::Plugins` - All built plugin and codec libraries, depends on `Ogre3D::Components`
 - `Ogre3D::RenderSystems` - All built rendersystem libraries, depends on `Ogre3D::Components`

 Typically, you only need to link `Ogre3D::Components`, but if you include headers from
 any of the other features in your code, you need to link the corresponding targets.

### Dear ImGui

With `component_overlay_imgui=True`, ImGui is compiled into and exported by `OgreOverlay`.
Since `14.6.1` the package also contains the imgui headers needed to use it, including
`imgui_internal.h` (e.g. for implot), in `include/OGRE/Overlay`. Do not link `imgui::imgui`
in addition to `Ogre3D::Components`: it is a second ImGui with a different `imconfig.h`
(export macros, `ImDrawIdx`). The imgui package is still a visible requirement, so a
conflicting imgui version in the dependency graph is reported.

### Wayland (Linux)

With `with_sdl=True`, the recipe sets two `sdl` options. On Linux, `pulse` and `alsa` are
turned off, since Ogre never initialises SDL's audio. On Windows, `sdl` is made shared, so that
`OgreBites.dll` and the application use the same SDL. A consumer can still override both.

With `with_wayland=True`, Ogre's EGL window support is built for Wayland instead of X11; one
build cannot do both. Ogre needs `externalWlDisplay` and `externalWlSurface`, e.g. from SDL's
Wayland video driver. `wayland` is made shared, so that SDL, Ogre and Mesa's EGL use the same
`libwayland-client`. `xkbcommon` is made shared too, since SDL loads it at run time by its
library file name. `with_x11=False` also removes X11 from the dependency graph, by turning
off the X11 options of `sdl`, `xkbcommon` and `pulseaudio`. The run environment sets
`XLOCALEDIR=/usr/share/X11/locale`, since conan's `xkbcommon` has no compose files.

The Ogre libraries' rpath does not include the `wayland` package, so `libwayland-client.so.0`
is found through the conan run environment (`conanrun.sh`, `LD_LIBRARY_PATH`). Without it, the
system `libwayland-client.so.0` is loaded instead. That works as long as there is one copy in
the process: SDL and Mesa load it by name and get the copy that is already loaded.

## Package options

| Option                          | Allowed values    | Default |
|---------------------------------|-------------------|---------|
| with_freetype                   | [True, False]     | True    |
| with_sdl                        | [True, False]     | True    |
| with_qt                         | [False, "5", "6"] | False   |
| with_wayland (Linux)            | [True, False]     | False   |
| with_x11 (Linux)                | [True, False]     | True    |
| install_samples                 | [True, False]     | False   |
| install_tools                   | [True, False]     | True    |
| bindings_csharp                 | [True, False]     | False   |
| bindings_java                   | [True, False]     | False   |
| bindings_python                 | [True, False]     | False   |
| rendersystem_direct3d11         | [True, False]     | True    |
| rendersystem_direct3d9          | [True, False]     | False   |
| rendersystem_metal (Macos)      | [True, False]     | False   |
| rendersystem_opengl             | [True, False]     | False   |
| rendersystem_opengl3            | [True, False]     | True    |
| rendersystem_opengles           | [True, False]     | False   |
| rendersystem_tiny               | [True, False]     | False   |
| rendersystem_vulkan             | [True, False]     | True    |
| with_moltenvk (Macos, vulkan)   | [True, False]     | True    |
| plugin_assimp                   | [True, False]     | True    |
| plugin_bsp                      | [True, False]     | True    |
| plugin_dotscene                 | [True, False]     | True    |
| plugin_exrcodec                 | [True, False]     | False   |
| plugin_freeimage                | [True, False]     | False   |
| plugin_glslang                  | [True, False]     | True    |
| plugin_octree                   | [True, False]     | True    |
| plugin_particlefx               | [True, False]     | True    |
| plugin_pcz                      | [True, False]     | True    |
| plugin_stbi                     | [True, False]     | True    |
| plugin_rsimage                  | [True, False]     | False   |
| component_bites                 | [True, False]     | True    |
| component_bullet                | [True, False]     | True    |
| component_meshlodgenerator      | [True, False]     | True    |
| component_overlay               | [True, False]     | True    |
| component_overlay_imgui         | [True, False]     | True    |
| component_paging                | [True, False]     | True    |
| component_property              | [True, False]     | True    |
| component_rtshadersystem        | [True, False]     | True    |
| component_terrain               | [True, False]     | True    |
| component_volume                | [True, False]     | True    |
| enable_imgui_32bit              | [True, False]     | True    |
| enable_astc                     | [True, False]     | True    |
| enable_dds                      | [True, False]     | True    |
| enable_double                   | [True, False]     | False   |
| enable_etc                      | [True, False]     | True    |
| enable_gl_state_cache_support   | [True, False]     | False   |
| enable_gles2_glsl_optimiser     | [True, False]     | False   |
| enable_meshlod                  | [True, False]     | True    |
| enable_node_inherit_transform   | [True, False]     | False   |
| enable_pvrtc                    | [True, False]     | False   |
| enable_quad_buffer_stereo       | [True, False]     | False   |
| enable_viewport_orientationmode | [True, False]     | False   |
| enable_zip                      | [True, False]     | True    |

To build and run tests, set `tools.build:skip_test=False` in `global.conf`, in `[conf]` or
`--conf` as part of `conan install`. *Note:* Since `13.6.4` you need to set option
`install_samples=True` in addition to the default options to actually to build and run
tests. For simplicity, we require this option to be enabled for older versions too.
You may need to set environment variable `CTEST_PARALLEL_LEVEL=1` when building with tests.


## Known recipe issues

  The recipe is tested on Windows and Linux. It will yet not work for Emscripten and
  Android, or other platforms for that matter.
  - Macos support (arm64, from `14.6.1`) is experimental and not fully tested: the package
    builds, plugins and rendersystems load and `Test_Ogre` passes, but rendering has not
    been verified. Libraries are built as dylibs, not frameworks. Ogre's app bundles
    (samples, `TestContext`) expect plugins as frameworks inside the bundle and do not run.
  - Vulkan on Macos (Ogre >= 14.6, untested in this recipe): Ogre's Vulkan render system
    draws to a `CAMetalLayer` (`VK_EXT_metal_surface`) through a Vulkan driver that runs on
    Metal. The Khronos loader (`vulkan-loader`) finds the driver at run time through its
    ICD manifest, so nothing links the driver:
    - `with_moltenvk=True` (default) adds `moltenvk` as a run requirement. Its run
      environment sets `VK_DRIVER_FILES` to MoltenVK's manifest, which makes the loader
      use MoltenVK only. Applications deployed without the conan run environment must ship
      `libMoltenVK.dylib` and its manifest, or rely on a driver installed on the system.
    - `with_moltenvk=False` uses a driver installed on the system: KosmicKrisp (LunarG's
      conformant Vulkan driver on Metal 4, in the Vulkan SDK or Homebrew's Mesa; Apple
      silicon and macOS 26 or later) or the MoltenVK of the Vulkan SDK (Intel Macs, older
      macOS). Use it when MoltenVK's `VK_DRIVER_FILES` would hide KosmicKrisp.
    - `rendersystem_metal` is Ogre's separate Metal render system. It is not needed for
      Vulkan on Macos; both can be built and chosen at run time.
  - OpenGL ES dependency are system installed for Debian-based linux only
  - Currently, migration to conan v2 causes SWIG to not work: `bindings_*` options are not
    functional yet. A workaround is to install swig on your system and set modify recipe
    by setting `_need_swig(self): return False`

## Non-exposed Ogre configuration

  The conan recipe does not expose all options of the Ogre build script. The following
  variables currently use their default values as defined by the Ogre build system.
  ```
    OGRE_STATIC
    OGRE_PROFILING
    OGRE_RESOURCEMANAGER_STRICT         # Default (2)
    OGRE_NODELESS_POSITIONING           # Deprecated
    OGRE_BITES_STATIC_PLUGINS           # TODO
    OGRE_BUILD_PLUGIN_CG                # Deprecated
    OGRE_BUILD_XSIEXPORTER              # Needs SoftImage (unsupported)
    OGRE_BUILD_MSVC_MP
    OGRE_BUILD_MSVC_ZM
    OGRE_BUILD_LIBS_AS_FRAMEWORKS       # Forced to false
    OGRE_CONFIG_STATIC_LINK_CRT
    OGRE_CONFIG_FILESYSTEM_UNICODE
    OGRE_CONFIG_THREADS                 # Default (3)
    OGRE_CONFIG_THREAD_PROVIDER         # Default (std)
    OGRE_CONFIG_ENABLE_TBB_SCHEDULER
    OGRE_CONFIG_ENABLE_GLES2_CG_SUPPORT
    OGRE_INSTALL_DOCS                   # Forced to false
    OGRE_INSTALL_PDB
    OGRE_INSTALL_VSPROPS
  ```

## Future recipe work:

  The following tasks are on the horizon for this recipe
  - [ ] Allow static build and add option fPIC
  - [ ] Ensure package info to follow native ogre's cmake and pkgconfig find scripts
  - [ ] Add support for Emscripten, Android, and other platforms
  - [ ] Rename package name to ogre and move to conan center?

## Developer Notes

  Procedure for making patch files for conanization and other fixes:
    - Clone the Ogre git repository and checkout the tagged release branch
    - Do necessary changes and create commit(s)
    - Create the patches using `git format-patch -1 --no-renames -o ../patches/`
    - The flag `-1` should coincide with the number of commits to create patch files of
    - Each patch name should be prepended with the version for which it is intended
    - Add each patch to the list of patches in `conandata.yml`
    - To add more patches to a release, you should first apply the existing patches and
      then add your fixes as additional commits.
