# Testing

Patch `0001` adds `tests/selected-controls/` to the Mixbus tree. A copy is in this repository under [`tests/selected-controls`](../tests/selected-controls).

The integration and recorded GUI tests below were run on Linux. Plugin multi-editing was also tested end to end on an M1 Mac. The integration test uses a separate configuration directory and the Dummy audio backend; the GUI tests use temporary sessions on a virtual display. Neither touches a real session.

## Integration test

`integration.lua` runs inside Mixbus's Lua environment and checks:

- 75 strip controls / 375 synchronous updates across selected routes;
- unselected routes are never changed;
- plugins matched by identity and occurrence, at different chain positions and with repeated instances;
- turning off the quick-group preference disables linking;
- Shift / NoGroup edits only the originating route;
- parameters with automation are skipped;
- deselection stops the linking;
- clean teardown.

## GUI tests

`create_gui_session.lua` and `create_plugin_gui_session.lua` create the test sessions (tracks Kick, Snare, Bass, Vocal). The real GUI was then driven on a virtual X display (Xvfb) with mouse and keyboard events. After each step, the saved session state was compared. The results are recorded as JSON:

| File | What was checked |
| --- | --- |
| `gui-result.json` | Mouse drag on EQ Lo Gain follows on the selected pair, the third track is unchanged. |
| `gui-led-result.json` | Gate, EQ and Comp on/off follow on the selected pair; Shift-click changes one track only. |
| `gui-fader-result.json` | Fader button off/on on the selected pair; trim unchanged; Shift-click override. |
| `gui-custom-lv2-result.json` | XT-GV GVerb+ custom LV2 UI: dry/wet drag 0.5 → 0.605 on the selected pair only. |
| `gui-drum-character-result.json` | XT-DC Drum Character: graph and preset changes on matching instances. |
| `gui-plugin-chain-result.json` | Batch insertion with distinct IDs; hover Delete; Shift+Delete; second-instance removal across different chain positions. |
| `gui-plugin-window-result.json` | Selection kept while opening the plugin selector; one editor vs. all editors; preference saved after a clean exit. |

## Not covered yet

- Custom VST, VST3 and AudioUnit editors
- Intel Mac and Windows builds
- Audio performance with large selections
- Mixed formats and mono/stereo variants of the same plugin
