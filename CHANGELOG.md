# Changelog

## v1.1.0 (2026-12-16)

- Double-click a native mixer control to restore the default on each compatible selected strip. The reset works even when the clicked control is already at its default.
- Preserve relative fader drags and the native Shift action. Skip unselected tracks, Master, Monitor and automated peer controls.
- Add [Linux GUI results](tests/selected-controls/gui-double-click-reset.json) for EQ low gain, compressor ratio, gate depth, fader and input trim.

Patch `0001` replaces the previous workflow patch. The optional selection frame in `0002` is unchanged.

## v1.0.1 (2026-11-30)

- Documented how to build on Apple silicon and recorded an end-to-end plugin multi-editing test on an M1 Mac.
- Corrected the README to say that selection linking requires **Group operations on selected tracks** to be enabled.
- Linked the versioned patch downloads from the README.

This documentation release includes both v1.0.0 source patches for Harrison Mixbus 12.1 (`mixbus+12.1`).

## v1.0.0 (2026-11-25)

First public release, for Harrison Mixbus 12.1 (`mixbus+12.1`).

- Linked controls across selected channels: trim, EQ, compressor, gate, sends, panner.
- Linked parameters of identical plugins (matched by format, plugin ID and occurrence), including custom LV2 interfaces.
- Linked on/off switches for processors and the Fader stage.
- Shift edits only the channel you touch.
- Batch plugin insertion from the selector and Favorites.
- Hover + Delete/Backspace removes the matching plugin from all selected channels.
- Multi-selection kept when clicking processor lists or opening the plugin selector.
- "Show only one plugin window at a time" option in the processor list menu.
- Optional patch: one blue frame around each selected strip.

Previously published as `mixbus-selected-controls`.
