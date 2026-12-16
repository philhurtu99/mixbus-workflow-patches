# Mixbus Workflow Patches

Workflow improvements for **Harrison Mixbus 12.1**, distributed as source patches.

Mixbus is a great console, but working on several channels at once means repeating the same move on every strip. These patches make the mixer behave the way you'd expect from a modern workflow: select the channels you care about and work on all of them at once, without losing your selection along the way.

> **Unofficial and experimental.** This project is not affiliated with or endorsed by Harrison. It is an AI-assisted contribution. Plugin multi-editing has been tested on Linux and Apple silicon. It ships **source patches**, not an installer.

![Kick and Snare selected, each outlined by one blue frame](docs/screenshots/selection-frame.png)

## What's in it

| Feature | What it does |
| --- | --- |
| **Linked controls** | Select several channels and turn a knob on one of them: trim, EQ, compressor, gate, sends and panner follow on every selected channel. |
| **Double-click reset** | Double-click a native mixer control to restore its default on every compatible selected strip. Each control uses its own default. |
| **Linked plugin parameters** | Identical plugins on selected channels stay in sync, including custom LV2 interfaces (presets, graphs). |
| **Linked switches** | Turning EQ, Comp, Gate, the other processors or the Fader stage on/off applies to the whole selection. |
| **Shift = this channel only** | Hold Shift and only the channel you touch changes. |
| **Batch plugin insertion** | Insert a plugin from the selector or drag it from Favorites: each selected channel gets its own independent instance, at the matching place in its chain. |
| **Hover-to-delete** | Hover a plugin and press Delete or Backspace (no click needed): the matching instance is removed from every selected channel. |
| **Selection stays put** | Clicking a processor list or opening the plugin selector no longer collapses a multi-selection to one channel. |
| **One editor or all editors** | Right-click a processor list → *Show only one plugin window at a time* chooses whether a batch insertion opens one editor or all of them. The choice is saved. |
| **Clean selection frame** | Each selected strip gets one blue outline from top to bottom; nothing inside the strip changes colour. |

### By example

Four tracks, **Kick**, **Snare**, **Bass** and **Vocal**. **Kick** and **Snare** are selected (click the first strip, Ctrl+click the second).

| You do this | You get this |
| --- | --- |
| Turn the EQ high gain on Kick to +4 dB. | Snare's EQ high gain moves to +4 dB too. Bass and Vocal are untouched. |
| Double-click Kick’s fader while it is already at 0 dB. | Snare’s fader returns to 0 dB too. Bass and Vocal keep their levels. |
| Both channels have an XT-DC Drum Character. Change a preset in Kick's editor. | Snare's XT-DC follows. Plugins are matched by format, plugin ID and occurrence, so the 2nd XT-DC on Kick drives the 2nd XT-DC on Snare, even with other plugins in between. |
| Click **Comp** on Kick to disable it. | Snare's Comp is disabled too. |
| Hold **Shift** and turn Kick's EQ gain. | Only Kick changes. |
| Add a reverb from the plugin selector. | Kick and Snare each get their own reverb instance. A channel that can't take the plugin is reported in a dialog. |
| Hover the reverb on Kick and press **Delete**. | The reverb is removed from Kick and Snare. Other instances and built-in strip processors are left alone. |

### What is never linked

- Selecting channels by itself copies nothing.
- Unselected channels, Master and Monitor are never changed.
- Dragging grouped faders preserves relative levels. Double-clicking resets each selected fader to unity.
- Parameters playing back automation are not overwritten.
- Selection linking requires **Group operations on selected tracks** (the quick-group preference) to be enabled.

## Screenshots

**Plugin selector open, Kick and Snare still selected**

![Plugin selector open with the multi-selection preserved](docs/screenshots/selection-preserved.png)

**Processor list menu with the one-window option**

![Processor list context menu](docs/screenshots/plugin-menu.png)

**All-windows mode:** two plugins inserted on two channels open four editors.

![Four editors after a batch insertion](docs/screenshots/all-windows.png)

**Single-window mode:** the same insertion opens only one editor.

![One editor after a batch insertion](docs/screenshots/single-window.png)

Captures come from the patched Mixbus 12.1 on Linux, default theme.

## The patches

Download the versioned source patches and checksums from [GitHub Releases](https://github.com/philhurtu99/mixbus-workflow-patches/releases). See the [changelog](CHANGELOG.md) for changes by version.

| File | Content |
| --- | --- |
| [`patches/0001-selected-channel-workflow.patch`](patches/0001-selected-channel-workflow.patch) | Linked controls, switches and plugin parameters, batch insertion/deletion, selection retention, editor-window option, and the test suite. |
| [`patches/0002-selection-frame.patch`](patches/0002-selection-frame.patch) | Blue frame around selected strips. Optional, applies on top of 0001. |

Base: Mixbus tag **`mixbus+12.1`** (commit `3c365afcc0b029b29ea57e111e6845a509d04fef`).

## Apply

For an upgrade from v1.0.x, start with a clean source tree. Patch `0001` includes the earlier workflow changes.

```sh
git clone https://github.com/philhurtu99/mixbus-workflow-patches.git
git clone --depth 1 --branch 'mixbus+12.1' git://git.ardour.org/harrison/mixbus mixbus
cd mixbus
git switch -c workflow-patches
git am ../mixbus-workflow-patches/patches/0001-selected-channel-workflow.patch
git am ../mixbus-workflow-patches/patches/0002-selection-frame.patch   # optional
```

Then build Mixbus as usual: see **[docs/BUILDING.md](docs/BUILDING.md)**. Other Mixbus versions may need the patches adapted.

You still need a licensed Mixbus installation: the Harrison DSP and bundled content are proprietary and are **not** included here. Official Mixbus updates do not include these changes; reapply the patches after updating, unless Harrison integrates them.

## Status and limitations

The v1.1.0 double-click reset was tested on Linux. The earlier Apple silicon test covered plugin multi-editing. Native double-click actions inside third-party plugin editors are outside the scope of this change.

- **Linux:** built (GCC, C++17) and tested.
- **macOS (Apple silicon)** — The experimental build compiles without source changes. Plugin multi-editing was tested end to end on an M1 Mac. See the [build instructions](docs/BUILDING.md#macos).
- **Windows:** not built or tested. Help is welcome.
- Verified: built-in strip controls, ACE plugins, and custom LV2 interfaces (XT-GV GVerb+, XT-DC Drum Character). Custom VST/VST3/AU editors are **not** validated yet.
- Mono/stereo variants and different formats (LV2 vs VST3…) of the same plugin are treated as different plugins.
- Batch-inserted copies configure their own I/O. Sidechain port names and custom pin connections are not cloned.
- Lua/API insertion and moving existing processors between channels are not expanded across the selection.

## Testing

The patch adds `tests/selected-controls/` to the Mixbus tree (also mirrored [here](tests/selected-controls)):

- `integration.lua`: 75 controls / 375 synchronous updates, plugin identity and occurrence matching, quick groups, Shift/NoGroup override, automation and deselection.
- `gui-*.json`: recorded results of real GUI runs (processor switches, Fader button, custom LV2 editors, batch insertion/deletion, editor-window modes).

Details in [docs/TESTING.md](docs/TESTING.md). Code-level notes for reviewers are in [docs/REVIEW.md](docs/REVIEW.md).

## Feedback

Bug reports, test results (especially from macOS users and VST3 plugins) and ideas are welcome in [Issues](https://github.com/philhurtu99/mixbus-workflow-patches/issues).

The goal is to propose these changes to Harrison for upstream inclusion. Nothing here implies that Harrison has reviewed or accepted them.

## License

The patches modify GPL-licensed Mixbus/Ardour source code and are distributed under the same terms: GNU General Public License, version 2 or later. [COPYING](COPYING) is Mixbus's upstream license file, including Harrison's notice about its proprietary logos, graphics and DSP, none of which are distributed here. Original copyright notices are retained. "Mixbus" and "Harrison" are trademarks of their respective owners. Screenshots show application behaviour only.
