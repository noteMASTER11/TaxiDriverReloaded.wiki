# Navigation and Map Controls

Version 5.0.2 retains shared map controls in the native Vue 3 UI App and Connected Phone.

| Action | Control |
| --- | --- |
| Inspect a location | Hold the left mouse button on the map and drag; use a finger drag on Connected Phone |
| Zoom in / out | **+ / −** |
| Follow the vehicle again | **◎**; also resets manual zoom |

Controls are available on driving maps, compact maps and the Fleet map. Dragging stops automatic centering and holds the inspection heading while the vehicle marker continues moving. Manual zoom ranges from one quarter to four times the normal map radius; the Dynamic zoom intensity setting still controls speed-dependent zoom.

## Vanilla navigation preferences

With TaxiDriver route guidance enabled, the game menu's floating-arrow and ground-marker preferences determine which navigation aids appear. TaxiDriver no longer enables both unconditionally. Turning TaxiDriver guidance off temporarily suppresses those aids; cleanup restores the captured preferences.

## Native screen visibility

The native app remembers its minimized and button-only state for the current CEF session, including layout recreation after opening the map or delivery screens. This preference is separate from shared gameplay settings and does not force Connected Phone into a minimized state.

The app and its native map hide when non-driving game screens own the UI, then return on the driving screen. Recreating the app returns its map to follow mode. Restarting the game/UI session may reset the minimized preference.

## Rendering

The native map uses a private instance through `nativeMinimap.lua` on BeamNG 0.40.5. Its camera, texture, utility objects and callbacks are separate from the stock Navigation app, so both maps can be visible together. Connected Phone uses its own canvas camera. Map controls participate in native occlusion masking; map-scale and pan transitions use bounded texture clearing.

Driving, compact and Fleet maps use one corner toolbar, 12 px from the top/right edges. The optional AI group comes first, followed by zoom/follow with an 8 px gap; when AI is hidden, zoom/follow occupies the corner directly. The compact speed-limit sign sits at the lower right.

See [[External Web UI]], [[Settings, Localization and Audio]] and [[Troubleshooting and Compatibility]].

## Earth maps and personal navigation (5.0.2)

On Earth, the private map follows the current streamed road graph through Earth's installed renderer in a separate environment. Its texture, utilities and index are independent of the stock Navigation widget. The compact map also renders while taxi mode is off; its inactive status badge no longer covers the whole map.

The compact footer shows Earth's current street or settlement and refreshes from the existing location API once per second. Whole-route distance and ETA use Earth GPS rather than the finite local graph.

Both A → B and vehicle → B support **Without a passenger**, a dedicated route screen and **End route**. A → B first visits A when necessary. Ending the owned route preserves a manually selected replacement GPS destination. See [[Earth Integration]] for steps and supported scope.
