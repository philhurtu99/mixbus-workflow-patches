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

**Not built or tested yet.** Contributions are welcome.

Build on macOS for your architecture (Apple Silicon or Intel) with CoreAudio and macOS dependencies. Upstream provides `tools/osx_packaging/osx_build` for packaging. You need the matching Harrison macOS DSP from your own licensed installation. Linux paths and binaries cannot be reused.

Things to check on macOS: native plugin windows, keyboard modifiers (Shift, Delete/Backspace) and the selected-channel behaviour in general.

## Windows

Not built or tested.
