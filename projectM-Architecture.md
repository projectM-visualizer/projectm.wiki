# projectM architecture overview

This page gives an overview of how libprojectM (4.x) is structured, how a frame is rendered and where to find things
in the source code. It's meant as a starting point for working on projectM itself. For building and setting up a
development environment, see [Getting started with projectM development](Getting-Started-With-projectM-Development).
For using the library in an application, see the [API reference](API-Reference).

## Overview

projectM reimplements the Milkdrop visualizer as a portable library. An application creates a projectM instance with
an OpenGL context, feeds it audio samples and calls a render function each frame. projectM analyzes the audio, runs the
current preset's equations and shaders, and draws the result into the application's framebuffer.

```
 Application (frontend)
   |  C API: projectM-4/*.h            playlist API: projectM-4/playlist*.h
   v                                     |
 libprojectM  <--------------------------+  libprojectM-playlist (optional)
   |- Audio          PCM data, FFT, beat detection values
   |- Presets        preset loading, Milkdrop preset rendering, transitions
   |- Renderer       OpenGL abstraction, textures, shaders, transitions
   |- UserSprites    Milkdrop-style sprites added by the application
   '- vendor/        glad, GLM, hlslparser, projectm-eval, stb_image
```

The repository has these top-level directories:

| Directory          | Contents                                                                                |
|--------------------|-----------------------------------------------------------------------------------------|
| `src/api`          | The public C API headers (`include/projectM-4/*.h`).                                    |
| `src/libprojectM`  | The core library.                                                                       |
| `src/playlist`     | The optional playlist library and its API headers (`api/projectM-4/playlist*.h`).       |
| `src/sdl-test-ui`  | A small SDL2-based developer test application (`ENABLE_SDL_UI`).                        |
| `vendor`           | Third-party code built into libprojectM.                                                |
| `tests`            | GoogleTest unit tests for both libraries.                                               |
| `presets/tests`    | Small presets for testing individual Milkdrop features.                                 |
| `cmake`, `docs`    | CMake modules and the Sphinx/Doxygen documentation sources.                             |

## The public API

The API is a plain C API, so it can be used from any language and from applications built with other compilers. The headers
in `src/api/include/projectM-4` are grouped by topic: `core.h` (create/destroy, loading presets), `audio.h` (adding PCM
data), `parameters.h` (settings), `render_opengl.h` (rendering), `callbacks.h`, `logging.h`, `user_sprites.h`,
`touch.h`, `debug.h` and `memory.h`. `projectM.h` includes all of them.

The functions are implemented in `src/libprojectM/ProjectMCWrapper.cpp`. An opaque `projectm_handle` points to a
`projectMWrapper`, a subclass of the C++ class `libprojectM::ProjectM` that forwards events to the application's C
callbacks. New API functions must be documented in the headers (with `@since`), as the documentation is generated from
them. The C++ classes are internal and not part of the API (`ENABLE_CXX_INTERFACE` exports a few of them, but this is
unsupported).

All API functions that render or load presets need the instance's OpenGL context to be current in the calling thread,
as loading a preset also compiles its shaders.

## Core: `ProjectM`

`ProjectM` (`src/libprojectM/ProjectM.cpp`) owns all parts of an instance:

- **`TimeKeeper`** tracks frame times (or the application's own time set with `projectm_set_frame_time()`), the preset
  duration, the transition progress and when a hard cut is allowed.
- **Audio storage** (`Audio::PCM`) receives the samples added by the application.
- **`PresetFactoryManager`** creates presets from files or data, choosing the factory by file extension.
- The **active preset**, plus the **transitioning preset** and the **`PresetTransition`** while a smooth transition is
  in progress.
- The **`TextureManager`**, **`ShaderCache`** and **`SpriteManager`**, shared by all presets of the instance.

`ProjectM::RenderFrame()` runs once per frame:

1. Update the timers and compute the audio data for this frame.
2. Decide whether the preset should change: when the preset duration has passed, or on a hard cut caused by a sudden
   volume increase. projectM itself doesn't choose the next preset. It fires the *preset switch requested* event, and
   the application (or the playlist library) loads one.
3. If no preset is loaded yet, load the built-in idle preset (`idle://`, with the projectM logo).
4. Render the active preset, and during a transition also the new one, each into its own framebuffer.
5. During a transition, blend both with the transition shader. Otherwise copy the active preset's image to the
   target framebuffer.
6. Draw the user sprites on top.

Preset loading (`ProjectM::LoadPresetFile()`) creates the preset, initializes it (which loads its textures and compiles
its shaders) and starts a smooth transition or a hard cut. If loading fails, the current preset stays active and the
*preset switch failed* event is fired.

## Audio

`src/libprojectM/Audio` turns the PCM samples into the values presets use:

- **`PCM`** stores the samples added with `projectm_pcm_add_*()` (mono or stereo, several sample formats) in a ring
  buffer.
- Each frame, **`FrameAudioData`** is computed: the waveform for both channels, the spectrum from **`MilkdropFFT`**,
  and the loudness values `bass`, `mid`, `treb` and `vol` with their attenuated (`*Att`) variants from **`Loudness`**,
  computed the same way as in Milkdrop.
- **`WaveformAligner`** aligns the waveform between frames, as Milkdrop does, so waves don't jitter.

`AudioConstants.hpp` has the sizes (e.g. the number of waveform and spectrum samples).

## Presets

### Preset interface and factories

`Preset` (`src/libprojectM/Preset.hpp`) is the interface of all preset types: `Initialize()`, `RenderFrame()`,
`OutputTexture()` and a few more. `PresetFactoryManager` maps file extensions to `PresetFactory` implementations.
Currently there is one: the Milkdrop preset factory (`MilkdropPreset/Factory.cpp`) for `.milk` files, which also
handles the built-in idle preset (`IdlePreset.cpp`).

### Milkdrop presets (`src/libprojectM/MilkdropPreset`)

A Milkdrop preset is a text file with settings (`zoom=1.0`), equation code (`per_frame_1=...`, `per_pixel_1=...`,
custom waves and shapes) and, from Milkdrop 2 on, HLSL shader code for the warp and composite shaders.

- **`PresetFileParser`** reads the file into key/value pairs and assembles the numbered code lines into code blocks.
- **`PresetState`** holds everything read from the file, plus per-frame state shared by the preset's parts (the main
  and blur textures, random textures, the audio data and render context of the current frame).
- **Equations** are compiled and run by [projectm-eval](https://github.com/projectM-visualizer/projectm-eval), a
  reimplementation of Milkdrop's `ns-eel2` expression language. The `*Context` classes register the variables of each
  code block with projectm-eval and run it: `PerFrameContext` (per-frame code), `PerPixelContext` (per-pixel/per-vertex
  code of the warp mesh), `WaveformPerFrameContext` and `WaveformPerPointContext` (custom waves) and
  `ShapePerFrameContext` (custom shapes). Values pass between blocks through the `q1`–`q32` and `t1`–`t8` variables,
  as in Milkdrop.
- **Shaders:** `MilkdropShader` takes a preset's warp or composite shader, which is HLSL (DirectX shader model 2/3),
  adds the declarations Milkdrop provides (samplers, texture sizes, helper functions like `GetBlur1()`), translates it
  to GLSL with **hlslparser** (`vendor/hlslparser`) and compiles it. The textures a shader uses are found by their
  sampler names (`sampler_<name>`, with prefixes for the wrap and filter mode such as `sampler_fw_main`, and
  `sampler_randXX` for random textures) and requested from the `TextureManager`.
- projectM's own shaders, e.g. for the warp mesh, blur passes and drawing waves, are GLSL files in
  `MilkdropPreset/Shaders`. They're embedded into the library at build time (`GenerateStaticShaders.cmake`, which
  creates `MilkdropStaticShaders`), and prefixed with the GLSL version for desktop OpenGL or OpenGL ES.

#### Rendering a Milkdrop frame

`MilkdropPreset::RenderFrame()` follows Milkdrop's render order. The preset has two framebuffers: the previous frame's
image and the current one, which are swapped after each frame.

1. Run the per-frame equations (`PerFrameContext`).
2. Draw the motion vectors onto the previous frame (`MotionVectors`).
3. Warp the previous frame with the per-pixel mesh and the warp shader (`PerPixelMesh`). The per-pixel equations run
   for each mesh vertex and move its texture coordinates (zoom, rotation, warp and so on).
4. Update the blur textures from the warped image (`BlurTexture`), if the preset uses them.
5. Draw the custom shapes (`CustomShape`), custom waves (`CustomWaveform`) and the main waveform (`Waveform`, with
   the modes in `Waveforms/`), then the darkened center (`DarkenCenter`) and the border (`Border`).
6. Draw the final composite into the other framebuffer (`FinalComposite`): with the preset's composite shader, or, for
   presets without one, with Milkdrop 1's video echo and filters (`VideoEcho`, `Filters`: gamma, brighten, darken,
   solarize, invert).

The image from step 5 becomes the "previous frame" of the next frame, which creates Milkdrop's feedback effects. The
composite only goes to the screen.

## Renderer (`src/libprojectM/Renderer`)

The renderer wraps OpenGL in small classes and holds the resources shared by all presets:

- **Resource classes:** `Shader` (compiling and linking programs, setting uniforms), `Texture`, `Sampler`,
  `Framebuffer` with `TextureAttachment`, `Mesh` with `VertexArray`/`VertexBuffer`/`VertexIndexArray`, `BlendMode`
  and `CopyTexture`.
- **`TextureManager`** loads textures used by presets from the texture search paths (`FileScanner`, with
  [stb_image](https://github.com/nothings/stb) from `vendor/stb_image`), from the application's texture load callback,
  or from built-in data: the noise textures (`MilkdropNoise`) and the idle preset's images. It also picks random
  textures and frees unused ones. `TextureSamplerDescriptor` combines a texture with a sampler (wrap/filter mode) and
  the uniform names it's bound to in a shader.
- **`ShaderCache`** keeps compiled shaders that several parts use.
- **Transitions:** `PresetTransition` blends the old and new preset during a smooth transition, using one of the
  built-in transition shaders in `TransitionShaders/`, which `TransitionShaderManager` compiles and picks at random.
  [Preset Transition Shaders](Preset-Transition-Shaders) describes how they work.
- **`RenderContext`** carries the per-frame render settings (time, frame number, viewport size, aspect ratio, warp
  mesh size, the texture manager and shader cache) to the presets.

### OpenGL loading (`Renderer/Platform`)

projectM supports OpenGL 3.3 core and OpenGL ES 3.0 or later. The GL functions are loaded with
[glad](https://github.com/Dav1dde/glad) (`vendor/glad`, generated glad 2 code, desktop GL or GLES depending on
`ENABLE_GLES`):

- **`GLResolver`** finds the GL function pointers, either through the application's load function
  (`projectm_create_with_opengl_load_proc()`) or through the platform's GL library: WGL, GLX, EGL (including ANGLE),
  macOS CGL or WebGL, using `DynamicLibrary`.
- **`GLProbe`** checks that the current context meets projectM's requirements.
- **`GladLoader`** initializes glad with the resolved functions.

`Renderer/OpenGL.h` includes the right glad header. All projectM code includes GL through it.

## User sprites (`src/libprojectM/UserSprites`)

Applications can add Milkdrop-style sprites (images with their own init and per-frame code) on top of the
visualization with the functions in `user_sprites.h`. `SpriteManager` keeps and draws them, and `MilkdropSprite`
implements Milkdrop's sprite format, using projectm-eval for its code.

## The playlist library (`src/playlist`)

The playlist library is a separate, optional library (`ENABLE_PLAYLIST`) that manages a list of presets and drives
preset switching. It only uses libprojectM's public C API:

- **`Playlist`** holds the items, the playback history and the shuffle and sort settings. It adds presets from
  directories (`.milk` files, optionally recursively).
- **`Filter`** removes items that match glob-like patterns (`projectm_playlist_set_filter()`).
- **`PlaylistCWrapper`** connects a playlist to a projectM instance. It registers for projectM's *preset switch
  requested* and *preset switch failed* events, picks the next preset and loads it with `projectm_load_preset_file()`
  (or lets the application load it via the preset load callback). It retries with another preset if one fails to load.

The playlist API is in `src/playlist/api/projectM-4/playlist*.h`.

## Third-party code (`vendor`)

| Library                                                               | Use                                                     |
|-----------------------------------------------------------------------|---------------------------------------------------------|
| [glad](https://github.com/Dav1dde/glad)                               | OpenGL / OpenGL ES function loader (generated code).    |
| [GLM](https://github.com/g-truc/glm)                                  | Vector and matrix math. Can come from the system (`ENABLE_SYSTEM_GLM`). |
| hlslparser                                                            | HLSL-to-GLSL translation of preset shaders. Originally from Unknown Worlds, with many projectM-specific fixes for Milkdrop's shader dialect. |
| [projectm-eval](https://github.com/projectM-visualizer/projectm-eval) | Expression evaluator for preset equations. A Git submodule. Can come from the system (`ENABLE_SYSTEM_PROJECTM_EVAL`). |
| stb_image                                                             | Image loading. The SOIL2 version of [stb_image](https://github.com/nothings/stb), which adds DDS and other formats. |

## Logging

`Logging.hpp` provides the `LOG_ERROR`, `LOG_WARN`, `LOG_INFO`, `LOG_DEBUG` and `LOG_TRACE` macros used throughout the
code. Messages go to the callback the application sets with `projectm_set_log_callback()`, filtered by the level set
with `projectm_set_log_level()`. DEBUG and TRACE messages are compiled out of release builds unless
`ENABLE_VERBOSE_LOGGING` is enabled.

## Tests

The unit tests in `tests/libprojectM` and `tests/playlist` use [GoogleTest](https://github.com/google/googletest) and
are built with `BUILD_TESTING=ON`. They link the library's object files directly, so they can test internal classes
too, e.g. the preset file parser, the expression contexts and the shader translation. The playlist tests replace the
few projectM API functions the playlist library calls with mocks (`ProjectMAPIMocks.cpp`). The tests also check that
every public API header compiles on its own.
