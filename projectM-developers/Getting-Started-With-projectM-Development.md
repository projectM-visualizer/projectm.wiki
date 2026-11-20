# Getting started with projectM development

This page is for anyone who wants to work on projectM itself: fixing bugs, adding features, improving Milkdrop
compatibility, writing documentation or tests. If you only want to use libprojectM in your own application, read
[Building libprojectM](Building-libprojectM) and the [Integration Quickstart Guide](Integration-Quickstart-Guide)
instead.

## What projectM consists of

projectM is split into several repositories in
the [projectM-visualizer organization](https://github.com/projectM-visualizer) on GitHub:

- [projectm](https://github.com/projectM-visualizer/projectm): this repository, with the core library
  (**libprojectM**), the optional **playlist library**, the C API headers, the unit tests and a small SDL-based
  developer test UI. Most contributions go here.
- [projectm-eval](https://github.com/projectM-visualizer/projectm-eval): the expression evaluator that runs the
  per-frame and per-pixel equations of Milkdrop presets. It's included in this repository as a Git submodule in
  `vendor/projectm-eval`.
- Frontends, i.e. the applications users actually run, e.g.
  [frontend-sdl-cpp](https://github.com/projectM-visualizer/frontend-sdl-cpp) (the standalone application, also on
  Steam) and [frontend-qt](https://github.com/projectM-visualizer/frontend-qt). See
  [projectM Applications](projectM-Applications) for the full list.
- Preset packs, e.g. [presets-cream-of-the-crop](https://github.com/projectM-visualizer/presets-cream-of-the-crop)
  (the default pack), [presets-milkdrop-original](https://github.com/projectM-visualizer/presets-milkdrop-original),
  [presets-projectm-classic](https://github.com/projectM-visualizer/presets-projectm-classic) and
  [presets-en-d](https://github.com/projectM-visualizer/presets-en-d). They're very useful for testing changes.

The [architectural overview](projectM-Architecture) explains how libprojectM is put together and where to find
things in the code.

## Getting help

- Ask questions and discuss ideas on [Discord](https://discord.gg/N9DyQfCH4j).
- Check the [issue tracker](https://github.com/projectM-visualizer/projectm/issues) before starting on something, as
  someone may already be working on it or there may be relevant discussion. Comment on an issue if you want to work on
  it.
- For bigger changes, e.g. new API functions or architectural changes, open an issue or ask on Discord first, so the
  approach can be discussed before you spend a lot of time on it.

## Getting the source code

Fork the [projectm repository](https://github.com/projectM-visualizer/projectm) on GitHub, then clone your fork,
including the submodule:

```bash
git clone --recursive https://github.com/<your-user-name>/projectm.git
cd projectm
git remote add upstream https://github.com/projectM-visualizer/projectm.git
```

If you cloned without `--recursive`, fetch the submodule with `git submodule update --init`.

New work is based on the `master` branch. Keep your branch up to date with `upstream/master`, e.g. with
`git fetch upstream` and `git rebase upstream/master`.

## Building for development

The general build instructions, dependencies and all CMake options are described in
[Building libprojectM](Building-libprojectM). For development, a few options are especially useful:

| Option                      | Use                                                                                          |
|-----------------------------|----------------------------------------------------------------------------------------------|
| `-DCMAKE_BUILD_TYPE=Debug`  | Debug build with symbols (for multi-config generators like Visual Studio, use `--config Debug` when building). |
| `-DBUILD_TESTING=ON`        | Builds the unit tests. Requires [GoogleTest](https://github.com/google/googletest) 1.10 or later. |
| `-DENABLE_SDL_UI=ON`        | Builds the SDL2-based developer test UI (`projectM-Test-UI`). Requires SDL2.                 |
| `-DENABLE_GLES=ON`          | Builds for OpenGL ES 3 instead of desktop OpenGL 3.3. Worth testing for rendering changes, as GLSL ES is stricter. |
| `-DENABLE_VERBOSE_LOGGING=ON` | Keeps TRACE and DEBUG log messages in release builds, e.g. the transpiled shader code.     |

For example, on Linux or macOS:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=ON -DENABLE_SDL_UI=ON
cmake --build build --parallel
```

Always build outside of the source tree, as explained in [Building libprojectM](Building-libprojectM). If the build
fails, see [Build Troubleshooting](Build-Troubleshooting).

## Running the tests

The unit tests are in `tests/libprojectM` (core library) and `tests/playlist` (playlist library). With
`BUILD_TESTING=ON`, run them with CTest from the build directory:

```bash
ctest --test-dir build --output-on-failure
```

Add `-C Debug` or `-C Release` for multi-config generators. You can also run the test executables
(`projectM-unittest` and `projectM-playlist-unittest`) directly to use GoogleTest's options, e.g.
`--gtest_filter=PresetFileParser.*`.

Most tests don't need an OpenGL context, e.g. the preset file parser, the expression code and the HLSL-to-GLSL shader
translation. Please add tests for your changes where possible, especially for bug fixes, so the bug can't come back.

## Trying out your changes

The unit tests can't check how presets look, so changes to rendering, shaders or preset loading should also be tested
by running projectM with actual presets:

- **Developer test UI:** `projectM-Test-UI`, built with `ENABLE_SDL_UI=ON`, plays presets from a `presets` directory in
  its data directory, which is `/usr/local/share/projectM` (or the working directory in builds with `DEBUG`
  defined), and visualizes audio from an SDL audio capture device (on Windows also the system's audio output, via
  WASAPI loopback). Use the arrow keys to switch
  presets, <kbd>Space</kbd> to lock the current preset and <kbd>R</kbd> for a random one.
- **Standalone application:** build [frontend-sdl-cpp](https://github.com/projectM-visualizer/frontend-sdl-cpp)
  against your libprojectM build, e.g. by pointing CMake's `CMAKE_PREFIX_PATH` to the install directory of your
  build. See [Using libprojectM in other CMake projects](Building-libprojectM#using-libprojectm-in-other-cmake-projects).
- **Your own test program:** for systematic tests, a small program that creates an OpenGL context (e.g. an offscreen
  one), loads presets one after another with `projectm_load_preset_file()`, renders a few frames with fixed audio data
  and frame times (`projectm_pcm_add_float()`, `projectm_set_frame_time()`) and reads back the pixels can compare a
  whole preset pack before and after your change. This finds regressions in presets you'd never look at manually.

For rendering changes, it helps to test on more than one GPU vendor and with an OpenGL ES build (`ENABLE_GLES=ON`), as
drivers differ in how strictly they follow the GLSL specification.

### Debugging tips

- Register a log callback with `projectm_set_log_callback()` and set the log level with `projectm_set_log_level()`
  (see `logging.h`) to see why a preset or shader fails to load. With `ENABLE_VERBOSE_LOGGING=ON` (or in debug builds),
  the log also contains the original and the transpiled shader code of failing shaders.
- `projectm_set_preset_switch_failed_event_callback()` reports presets that couldn't be loaded and why.
- Preset problems are usually in one of three places: the preset file parser (`PresetFileParser`), the expression
  code (projectm-eval and the `*Context` classes), or the HLSL-to-GLSL translation of the warp and composite shaders
  (`MilkdropShader` and `vendor/hlslparser`). The [architectural overview](projectM-Architecture) describes each.
- Compare with Milkdrop if you can. The [Milkdrop source code](https://github.com/alexfreud/winamp/tree/community/Src/Plugins/Visualization/vis_milk2)
  is the reference for how presets are supposed to behave. See also [Milkdrop Compatibility](Milkdrop-Compatibility).

## Making a pull request

The general process is described in the [contribution guidelines](projectM-Developer-Guidelines). In short:

1. Create a branch for your change from an up-to-date `master`.
2. Keep each pull request focused on one change. Several small, separate PRs are much easier to review than one big
   one.
3. Follow the existing code style. A `.clang-format` file is in the repository root.
4. Build and run the unit tests, and test your change with presets if it affects rendering.
5. Open the pull request against `master` with a description of what you changed, why, and how you tested it. Link
   the issue it fixes, e.g. with "Fixes #123".

The CI workflows in `.github/workflows` build projectM on Linux, Windows, macOS, Android and Emscripten, and run the
unit tests on all of them except Android. For first-time contributors, a maintainer has to approve the workflow runs first, so don't worry if the
checks don't start right away. Maintainers review pull requests as time allows and may ask for changes. Push the
changes to the same branch, and the pull request is updated automatically.
