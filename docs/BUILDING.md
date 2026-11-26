# Building

These patches change Mixbus source code. To use them you build Mixbus yourself, then supply the proprietary Harrison components from your own licensed installation.

Start from the patched tree described in the [README](../README.md#apply).

## Linux

This is the configuration the patches were built and tested with (GCC, C++17).

1. Install the usual Ardour/Mixbus build dependencies for your distribution (GTK2, Boost headers, libsndfile, liblo, LV2/lilv, fftw, rubberband, ALSA/JACK/PulseAudio, …). If your distribution doesn't ship Boost headers you want system-wide, you can unpack them in a private directory and pass it with `--boost-include`.

2. Configure, build and install into a user prefix so the vendor installation stays untouched:

   ```sh
   PREFIX="$HOME/.local/opt/mixbus-workflow"

   ./waf configure --optimize --cxx17 --program-name=Mixbus \
       --with-backends=alsa,jack,pulseaudio,dummy \
       --prefix="$PREFIX" --noconfirm
       # add --boost-include=/path/to/boost/include if needed
   ./waf -j"$(nproc)"
   ./waf i18n_mo      # generates translation catalogs; run it before install
   ./waf install
   ```

   `./waf i18n_mo` is required for translated menus. Enabling NLS alone does not generate the catalogs.

3. Copy the proprietary Harrison parts from your licensed Mixbus 12.1 installation (for example `/opt/Mixbus-12.1.0`), unchanged:
   - the Harrison LADSPA DSP into `$PREFIX/lib/ardour12/ladspa/`
   - the Harrison VAMP module, if you use it
   - LV2 plugins, sound content and the video helper can stay in the vendor installation.

4. Launch `$PREFIX/bin/mixbus12` (or the binary under `$PREFIX/lib/ardour12/`). To make it your default, add a per-user `~/.local/share/applications/mixbus12.desktop` that points to it. Remove that file to go back to the vendor build.

## macOS

**Experimental.** Built on Apple Silicon (arm64, Apple clang, Homebrew dependencies). It compiles without errors and starts as far as the Audio/MIDI Setup dialog. The patched features have not been tested on macOS yet. Intel Macs have not been tried.

The patches need no source changes on macOS. Only the build setup below differs from Linux.

1. Install Xcode (or the Command Line Tools) and [Homebrew], then the dependencies:

   ```sh
   brew install boost glib glibmm@2.66 libsigc++@2 cairomm@1.14 pangomm@2.46 \
       libsndfile libsamplerate liblo taglib vamp-plugin-sdk rubberband aubio \
       fftw flac libogg libvorbis libarchive libxml2 curl libusb libwebsockets \
       lv2 lilv serd sord sratom jpeg-turbo libpng gettext pkgconf
   ```

2. Configure, build and install into a separate prefix. Use the arguments shown below. They differ from Linux in these ways:
   - `-DDISABLE_VISIBILITY` stops the bundled GTK (`libs/tk/ytk`, `libs/tk/ydk`) from emitting symbol aliases. Recent Homebrew glib enables those aliases, and the macOS linker rejects them with `aliases are not supported on darwin`.
   - libarchive, the glibmm/cairomm/pangomm 2.4 series and jpeg-turbo are keg-only in Homebrew, so their paths are passed explicitly. Without them the build fails with `'archive.h' file not found`.
   - Do not pass `--arch=arm64`. The value is passed to the compiler as is and breaks configuration. A native build needs no architecture flag.

   ```sh
   B="$(brew --prefix)"
   PREFIX="$HOME/mixbus-workflow"
   export PKG_CONFIG_PATH="$B/opt/libarchive/lib/pkgconfig:$B/opt/libxml2/lib/pkgconfig:$B/opt/curl/lib/pkgconfig:$B/opt/libsigc++@2/lib/pkgconfig:$B/opt/glibmm@2.66/lib/pkgconfig:$B/opt/cairomm@1.14/lib/pkgconfig:$B/opt/pangomm@2.46/lib/pkgconfig:$B/lib/pkgconfig"
   export CFLAGS="-DDISABLE_VISIBILITY" CXXFLAGS="-DDISABLE_VISIBILITY"

   python3 ./waf configure --optimize --cxx17 --program-name=Mixbus \
       --with-backends=coreaudio,dummy \
       --boost-include="$B/include" \
       --also-include="$B/include,$B/opt/libarchive/include,$B/opt/jpeg-turbo/include" \
       --also-libdir="$B/lib,$B/opt/libarchive/lib,$B/opt/jpeg-turbo/lib" \
       --prefix="$PREFIX" --noconfirm
   python3 ./waf -j"$(sysctl -n hw.ncpu)"
   python3 ./waf i18n_mo
   python3 ./waf install
   ```

3. GTK on macOS looks for theme engines with a `.so` suffix, as upstream's `tools/osx_packaging/osx_build` does. Without this copy, Mixbus shows `Unable to locate theme engine "clearlooks"` and the theme is missing:

   ```sh
   cp "$PREFIX/lib/ardour12/engines/libclearlooks.dylib" "$PREFIX/lib/ardour12/engines/libclearlooks.so"
   ```

4. Copy the proprietary Harrison parts from your licensed `Mixbus12.app`, unchanged:

   ```sh
   APP=/Applications/Mixbus12.app/Contents
   mkdir -p "$PREFIX/lib/ardour12/ladspa" "$PREFIX/lib/ardour12/vamp"
   cp -R "$APP/lib/ladspa/." "$PREFIX/lib/ardour12/ladspa/"     # strip/harrison_channelstrip12.so
   cp "$APP/lib/harrison_vamp.dylib" "$PREFIX/lib/ardour12/vamp/"
   ```

   Use a vendor installation of the same version as the source (12.1). A DSP from another 12.x release has not been checked.

5. Launch with `$PREFIX/bin/ardour12`. That is a shell wrapper: it sets `ARDOUR_DATA_PATH`, `ARDOUR_CONFIG_PATH`, `ARDOUR_DLL_PATH`, `GTK_PATH` and `VAMP_PATH`, then runs `$PREFIX/lib/ardour12/ardour-12.1.2`. To get a Dock icon, you can point a small `.app` bundle at the same command. This build is not a relocatable bundle. The binary loads its internal libraries from the build tree, so keep the source/build directory, or use `tools/osx_packaging/osx_build` for a self-contained app.

Notes:
- On macOS, Mixbus always keeps its settings in `~/Library/Preferences/Mixbus12`, shared with the vendor installation. Back that folder up before the first launch.
- Hover-to-delete responds to the Mac Delete key, which macOS reports as BackSpace. It also responds to fn+Delete (forward Delete). Cmd isn't in the patch's excluded modifier list, so Cmd+Delete also deletes.
- Still to check on macOS: native AU/VST3 plugin windows, keyboard modifiers and the selected-channel behaviour in general.

[Homebrew]: https://brew.sh

## Windows

Not built or tested.
