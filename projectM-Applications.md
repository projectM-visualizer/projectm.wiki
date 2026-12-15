# Applications using projectM

This page contains a (non-exhaustive) list of applications either directly being developed by the core projectM team or
provided by third-party developers.

**Important:** Please note that the core projectM developers can only provide support for applications that are part of
the main project. We cannot give you any advice or technical support for third-party apps.

## Applications provided by the projectM team

These applications are developed by the core projectM team as open-source projects and supported via the GitHub project
pages. They are development previews, which are not feature-complete and may have bugs, as projectM is currently
undergoing heavy development.

- [Standalone Application](https://github.com/projectM-visualizer/frontend-sdl-cpp/releases) (projectMSDL 2.0 pre-release)  
  Available for Windows, macOS and Linux (also as `.deb` and `.tar.gz`). Requires the latest
  [Microsoft Visual C++ redistributable package](https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)
  to run on Windows. Report issues in the [frontend-sdl2](https://github.com/projectM-visualizer/frontend-sdl2/issues)
  repository.
- [Steam Release](https://store.steampowered.com/app/1358800/projectM_Music_Visualizer/)  
  Available for Windows, macOS and Linux. It's free and doesn't require Steam to be running. On Windows and Linux, it's
  the same as the standalone development preview; the macOS version is still the old 3.1.12 release.
- [Standalone Rust Application](https://github.com/projectM-visualizer/frontend-sdl-rust/releases/tag/v0.1.0)  
  Development preview for macOS (signed).
- [Windows Store App](https://www.microsoft.com/store/apps/9NDCVH0VCWJN)  
  For Windows and Xbox. Still the old 3.1.12 release. Report issues in the
  [frontend-uwp](https://github.com/projectM-visualizer/frontend-uwp/issues) repository.
- [Music.app Plugin](https://github.com/kblaschke/frontend-music-plug-in/releases/tag/v3.0-pre1)  
  A visualization plug-in for the macOS Music app. Currently only available as an _unsigned_ development preview.
- [Standalone Qt Application](https://github.com/projectM-visualizer/frontend-qt)  
  Qt-based (Qt5/Qt6) desktop apps for Linux with [PipeWire](https://pipewire.org/),
  [PulseAudio](https://www.freedesktop.org/wiki/Software/PulseAudio/) and JACK audio backends, with a preset playlist
  manager, preset rating support and a configuration dialog. Available as source code, requires libprojectM 4.x.
- [GStreamer Plugin](https://github.com/projectM-visualizer/gst-projectm/)  
  Visualizer element for GStreamer pipelines.

Source code and other resources, mostly aimed at developers:

- [Library source code](https://github.com/projectM-visualizer/projectm/)
- [ALSA, XMMS, Winamp, JACK](https://sourceforge.net/projects/projectm/files/) (legacy 2.x sources for historic
  purposes, unmaintained since 2012)

## Applications by third-party developers

This is a list of applications, players and plug-ins using projectM for visualizing audio content, either as a
standalone visualizer or part of a larger application. All these sources are maintained by people not (directly)
involved in projectM core development and some of these apps might even be closed source or commercial products.

- [Brew](https://formulae.brew.sh/formula/projectm)  
  Homebrew package for macOS. Still the old 3.1.12 release. Also comes with the development files.
- [Cometfly](https://play.google.com/store/apps/details?id=com.hyphen05.cometfly) (Google Play)  
  Cometfly is a Material 3 Expressive MilkDrop visualizer for Android, optimized for phones, foldables, tablets and
  TVs. It's focused on being user friendly and well designed whilst still giving power users a rich feature set. It
  visualizes music playing in any app on your device, or music from another device via the microphone. Built with
  projectM 4, it has a solid library, with playlists, thumbnails, and easy discovery of popular preset packs you can
  download in the app. It's free with no ads, and an optional one-time purchase unlocks more features and fine
  grained controls.
- [Android Standalone App](https://play.google.com/store/apps/details?id=com.psperl.prjM)  
  Available in the Google Play Store, this app can visualize audio played on most modern Android devices. It is
  available as an ad-supported free version and an ad-free paid version. The apps are being developed and published by
  one of the original projectM authors, Peter Sperl.
- [Android TV / Google TV App](https://play.google.com/store/apps/details?id=com.psperl.projectMTV) (paid)  
  A special Android TV version of the app above, available in the Google Play Store. Developed and published by Peter
  Sperl.
- [ProjectM TV](https://github.com/johnneerdael/projectm-tv) (Android TV / Google TV)  
  Free and open-source (LGPL 2.1) visualizer for Android TV, installed as an APK (no Play Store) and updated through
  GitHub releases. It visualizes the music another app plays on the TV and ships with a curated pack of 9,606 presets
  from the *Cream of the Crop* collection. Based on projectM 4.1.7 including
  [unreleased merged fixes](https://github.com/projectM-visualizer/projectm/pull/1031), plus TV-specific work: audio detection that also works
  on NVIDIA SHIELD Dolby output, preset shaders compiled in the background to avoid freezes at preset switches,
  adaptive resolution to hold the frame rate, track title and artist from the playing app, and no network access unless
  optional auto-update is enabled. 2 GB of RAM or more is recommended.
- [VLC Media Player](https://www.videolan.org/vlc/)  
  Open-source media player for many formats and devices. Uses projectM as a visualization plug-in (not included on all
  platforms though).
- [Kodi](https://kodi.tv/)  
  On most platforms, Kodi comes with a projectM plug-in in the official add-on repository.
- [UltraStar Deluxe](https://usdx.eu/)  
  A free and open source karaoke game for PC, similar to SingStar.
- [Silverjuke](https://www.silverjuke.net/)  
  An open-source jukebox application that uses projectM for added visual appeal, but hasn't seen much activity in the
  last years.
- [Clementine Music Player](https://www.clementine-player.org/)  
  Qt-based cross-platform music player inspired by Amarok 1.4 using projectM to visualize played audio.
- [VCV Rack](https://vcvrack.com/)  
  The open-source Eurorack modular synthesizer simulator for Windows/Mac/Linux. ProjectM comes in two flavours LFMEmbedded and LFMFull that can be added 
  to your account from here (https://library.vcvrack.com/?query=&brand=RPJ&tag=&license=) 
- [Eyedrop Music Visualizer](https://play.google.com/store/apps/details?id=net.protyposis.android.eyedrop) (Android)  
  Android music visualizer powered by projectM 4 and optimized for phones, tablets, and TVs. 
  Supports playback and microphone input visualization. 
  Integrates media controls and now-playing information from most modern media players. Free and ad-free.
- [projectM-iOS](https://apps.apple.com/us/app/projectm-ios/id6833037520) (iPhone and iPad)  
  Music visualizer for iOS and iPadOS 26 or later, using libprojectM and the Milkdrop presets. Visualizes audio shared
  from other apps (system/app content capture), the microphone or a built-in reference track. Free, with an optional
  in-app preset library. Open source ([source code](https://github.com/Coastrnaut/projectm-ios)); please report issues
  in its [issue tracker](https://github.com/Coastrnaut/projectm-ios/issues).

If you know of any other application using projectM that's missing in the list, feel free to add it.