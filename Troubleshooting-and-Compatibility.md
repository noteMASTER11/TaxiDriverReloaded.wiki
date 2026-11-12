# Troubleshooting and Compatibility

## Supported environment

- Target: BeamNG.drive 0.40.5 (TaxiDriver 5.0.2).
- Mode: Free Roam.
- Map requirement: usable road graph.
- Best map results: bus stops, parking/site data, points of interest, and correctly configured gas-station facilities.

## TaxiDriverHUD is not available

Check that the archive contains:

```text
ui/modules/apps/TaxiDriverHUD/app.json
```

directly under the archive root. An extra folder around `lua`, `ui`, and `mod_info` prevents automatic injection.

Also verify that only one TaxiDriver copy is active. Remove either the packed or unpacked duplicate, then reload UI or restart the game.

## Start Shift does nothing

The backend refuses startup when:

- there is no active player vehicle;
- the current map has no usable road graph;
- Realistic Mode is enabled but required Free Roam gas-station functions are unavailable.

The phone should show a localized warning. Check `beamng.log` for entries tagged `taxiDriver` if the UI does not update.

## Dispatcher remains at 0 of 12

Offer generation is intentionally incremental. Large or unusual graphs can take longer than earlier synchronous versions.

If no offer appears after a reasonable period:

1. confirm the vehicle is on or near a public drivable road;
2. test an official map with a known road graph;
3. search the log for `Unable to generate taxi offer`;
4. check for another mod replacing route, map, or facility functions;
5. remove duplicate TaxiDriver installations.

Since 3.4.2 RC, starting dispatcher search creates:

```text
settings/TaxiDriver/route_cache/routes_[map-name]_[map-id].json
```

Each offer that reaches the UI is appended to the file's `routes` array. If the
folder stays empty while offers are visible, confirm that only the current
`taxidriver.zip` is enabled and restart BeamNG so it reloads the new GE Lua
extension. When live generation fails, TaxiDriver can republish compatible
records already captured for that map; an empty first-run cache cannot invent a
route before at least one offer has been generated successfully.

Multi-stop rides require at least 20 semantic candidates. Their absence is normal on sparse maps and should not block regular rides.

Deliveries require a reachable route of at least 2 km. The dispatcher normally targets 5–7 deliveries but may retain fewer distinct routes on extremely small graphs. Spatial-diversity checks relax after bounded attempts and should not leave the entire pool empty.

## Pickup is in an odd location

TaxiDriver projects semantic anchors toward the road edge but depends on map node radius, legal direction, and site placement. Incorrect road widths or distant semantic objects can produce imperfect positions. The fallback prioritizes route validity over perfect curb alignment.

## Door does not open

Door animation depends on vehicle trigger names and structure. It is optional. Boarding and alighting continue after the timer even when no supported passenger-side trigger is found.

Cargo loading/unloading uses the same best-effort approach with trunk, tailgate, or cargo-door triggers. The delivery continues normally when the vehicle exposes no compatible trigger.

## Boarding screen does not finish

Boarding is controlled by a three-second simulation timer, not by confirmation that the door physically closed. Ensure the game is not paused and that the active vehicle has not changed. A vehicle reset normally terminates the shift; the Cheat Zone God Mode toggle can preserve it for testing.

## Vehicle parts take several seconds to apply

Install 3.0.0 Beta or newer. TaxiDriver telemetry and cargo support are now lazy-loaded, and Vehicle Config suspends the UI root plus vehicle-side scans while BeamNG rebuilds the vehicle VM. After leaving Vehicle Config, TaxiDriver waits 1.5 seconds before restoring telemetry, cargo mass, and energy reads. If the delay remains, enable Debug logging and include `[TaxiDriver] area=vehicle` records with the report.

## Map appears on the wrong screen

The backend accepts minimap transforms only in navigation phases. If a stale map remains:

1. close/reopen the UI App;
2. leave and re-enter the UI layout;
3. verify there is not a second unpacked TaxiDriver UI script;
4. verify the current build includes the private `nativeMinimap.lua` adapter; the stock Navigation app should coexist with TaxiDriver.

The minimized dashboard owns a separate minimap rectangle. If its map geometry is stale after resizing the UI App, reopen the full phone and minimize it again so the normalized rectangle is recalculated.

## UI App text and borders look blurry

BeamNG's **UI Maximum Resolution** setting can render the complete UI layer below the game-window resolution and then stretch it. This affects TaxiDriver and native BeamNG apps alike; CSS inside an individual UI App cannot opt out of the final upscale.

Open **Options → User Interface** and set **UI Maximum Resolution** to **None/Disabled** for native-resolution rendering. If the interface becomes too small, resize TaxiDriver through the UI Apps editor and use its font-size setting instead of lowering the global UI resolution.

## Cargo mass remains after a delivery

TaxiDriver clears cargo mass on completion, cancellation, reset, vehicle switch, mission end, deserialization, and extension unload. If a duplicate packed/unpacked installation runs two GE or Vehicle Lua extensions, cleanup commands can target the wrong instance. Remove the duplicate, reset the vehicle, and reload the session.

## Penalties feel too sensitive

Choose Relaxed or Easy on Home. Relaxed disables monetary, rating and cargo-damage penalties and retains rush bonuses after expiry. Easy limits combined direct fines and fare reductions to 10% of estimated fare with mild rating losses. Fuel and repair purchases remain service costs. See [[Settings, Localization and Audio]].

Passenger mood also matters. Low-mood passengers can apply a multiplier, while high-mood passengers can ignore eligible episodes.

## Passenger demands an early stop

This is triggered by accumulated passenger stress from speeding, collisions, and harsh manoeuvres. It is not a police event. Vehicle input is deliberately overridden until the exit sequence completes.

## Refuel button is absent

The orange Refuel action appears only when:

- TaxiDriver is online;
- Realistic Mode was enabled before the shift;
- settings/profile/fuel overlays are not already open.

## No compatible fuel station is found

The map must expose `gasStation` facilities and the active vehicle must report a compatible energy storage. A station's `energyTypes` may limit compatibility.

Vehicles with custom or unsupported storage types can drive in normal mode but may not use TaxiDriver refueling.

## Slider cannot buy fuel

The maximum is limited by both free tank/battery capacity and wallet balance. A nearly full tank or insufficient balance can reduce the range to zero.

The vehicle must remain within the station and at or below 2 km/h.

## Refueling is interrupted

The transaction is cancelled before charging the wallet if the vehicle moves, leaves the station, changes, resets, the station context disappears, or the mode goes offline.

## Sounds ignore the game volume

TaxiDriver reads BeamNG's **Interface Volume**, not master or vehicle volume alone, and multiplies it by the TaxiDriver sound-volume setting. Verify Silent Mode is disabled, the required sound-group switch is enabled, and use the adjacent **Test** button. The Test button skips disabled groups. The UI listens for `SettingsChanged`, so the effective volume should update without reopening the app.

## Connected Phone Test works but game-event sounds do not play on iPhone

Install TaxiDriver 2.24.0 or newer, then reload Connected Phone and tap once anywhere inside the TaxiDriver page. Safari requires a user interaction before it allows Web Audio to run. Version 2.24.0 uses one unlocked audio context for all seven sound groups and queues eligible events for up to five seconds while that context is suspended or still decoding.

If sound stops after switching applications, return to Safari and tap the page again. Also verify that the iPhone is not in Silent Mode, the browser tab is audible, TaxiDriver Silent Mode is disabled, and the relevant sound-group switch is enabled.

## Cheat Zone rating does not update or causes a Fatal Lua Error

Install version 2.22.2 or newer. Version 2.22.0 could leave the old visible value after pressing **Set**. The short-lived 2.22.1 callback fix could generate invalid conditional Lua control flow. Version 2.22.2 uses a plain serialized command and republishes authoritative profile/HUD state.

## Tank / battery level sends the wrong percentage

Install 3.0.0 Beta or newer. The **Set** button reads the current HTML range value directly and sends it through the same `core_vehicleBridge` energy-storage path as Realistic Mode. With Debug logging enabled, verify the selected value in `[TaxiDriver] area=operation event=cheatSetEnergyPercent.begin` and the storage count in `energy_percent_applied`.

## Experimental External Web UI does not open

Connected phone is experimental. It requires:

- free TCP port **8085** on the computer's private IPv4 address;
- inbound private-network permission for `BeamNG.drive.x64.exe` in the operating-system firewall;
- both devices on the same LAN without guest/client isolation;
- the Connected phone toggle enabled for the current session.

If another process occupies port 8085, BeamNG cannot create the native all-interface listener. If BeamNG.drive is denied network access, the server can run locally but the phone cannot reach it. A URL working at `127.0.0.1` tests only loopback and does not verify subnet access.

Install 3.2.1 Beta or newer when Share shows an empty QR or writes `127.0.0.1`. The mod now falls back to Windows hostname resolution when BeamNG exposes only loopback. Search `beamng.log` for `[TaxiDriver] area=lan`. Successful startup includes records similar to:

```text
hostname_discovery count=2 hostname="DESKTOP-..." success=true
address_candidate address="192.168.x.x" bindable=true score=50
address_selected address="192.168.x.x" candidateCount=2
external_ui_started address="192.168.x.x" port=8085 transport="native_any"
```

`lan.json` is written only after a candidate succeeds. Its absence after a failed attempt is therefore expected. Also check VPN/virtual adapters and router AP isolation. See [[External Web UI]] for the complete checklist.

On affected native Linux installations, install 4.0.1 or newer and enter the computer's private IPv4 address in **Settings → Connected phone → Manual LAN IP**. Use the address shown by the operating system or router, not `127.0.0.1`. TaxiDriver will still validate and bind-test it before starting the server.

## External Web UI connects but Live trip state fails

Install TaxiDriver 2.23.0 or newer. Earlier lightweight external loaders initialized the BeamNG bridge but did not submit the event subscription required for custom GUI hooks. Commands could reach the game while `TaxiDriverHUDState` was never delivered back to the browser.

After updating, restart BeamNG so it reloads the ZIP, enable Connected Phone again, and reload the page. If the problem remains, search the current `beamng.log` for `taxiDriver`, `taxiDriverLan`, and `WebWSServer` entries.

## External Web UI loads but has no roads

Install 5.0.2, fully restart BeamNG, close the old phone tab and reopen the current Share URL so resource revision `513` is loaded. The phone uses revision-aware map polling over the command callback channel; a five-second watchdog retries a lost response and ignores stale callbacks.

Wait for the detailed loader to finish, keep the game running, and make sure the trip or Fleet map is visible. Sparse or custom maps may still not expose terrain tiles or a complete road graph. Reload the external page after the level has fully loaded if the cached revision remains stale.

In 3.0.0 Beta, also verify that **External map** is enabled. If roads appear but terrain does not, enable **Terrain layer** or confirm that the map exposes usable minimap tiles.

## In-game and Connected Phone screens disagree

Install 3.0.0 Beta or newer. HUD packets now carry an epoch and revision; a missed or delayed patch triggers an automatic full-state request. Restart BeamNG after replacing the ZIP so both the external bootstrap and game runtime use the same cache revision. Include `[TaxiDriver]` LAN/runtime records if divergence persists.

## Settings reset to defaults

TaxiDriver deliberately recreates a file when JSON is invalid or its `schemaVersion` is unsupported. Inspect:

```text
current/settings/TaxiDriver/settings.json
current/settings/TaxiDriver/difficulty.json
current/settings/TaxiDriver/profile.json
current/settings/TaxiDriver/progress.json
current/settings/TaxiDriver/shiftshistory.json
current/settings/TaxiDriver/fleet.json
current/settings/TaxiDriver/lan.json
```

Restore a compatible backup or allow the file to be recreated.

## AI reports Route Done before the destination

Install 3.4.1 RC or newer. TaxiDriver observes BeamNG's native `Route Done` and compares the vehicle with the physical trip/fuel target. A completion outside the gameplay radius immediately rebuilds the route from the current road segment, up to three times.

With debug logging enabled, look for `stock_route_done_before_target`, `stock_route_started` and `stock_route_done`. The route-start record includes route source (`gps`, `autonomous`, or fallback), node preview, target-edge direction and retry count.

If the map repeatedly completes outside the target, try toggling **Strict GPS route**. Enabled follows the displayed shortest route; disabled lets TaxiDriver select a legal target-edge approach.

## AI follows or brakes incorrectly

Native BeamNG AI owns steering, traffic lights, engine and gearbox behavior. TaxiDriver's traffic guard only applies a temporary speed limit for a lead vehicle or a predicted curved-path conflict. Check `followingTimeGap`, `minimumFollowingDistance` and `brakingDeceleration`, then include the exact vehicle/configuration and whether the issue reproduces with ordinary BeamNG traffic AI.

The AI journal fields `obstacleDistance`, `timeToCollision`, `curvedPathRisk`, `targetSpeed` and `appliedDeceleration` show why TaxiDriver requested a lower speed.

## A fleet driver stops working

Open **My Fleet** and inspect its status. **Waiting for salary** means the wallet could not cover the next ten-minute wage; the worker resumes when the wage becomes affordable. **Planning route** can appear temporarily while the current map graph cannot supply a route in the configured distance range. If the vehicle itself was deleted or replaced by another mod, TaxiDriver removes the stale live employee while retaining completed statistics.

## Capturing a detailed AI failure

Enable **AI trip debug log** in AI Driver settings before taking control. TaxiDriver immediately creates a streaming file in:

```text
%LOCALAPPDATA%\BeamNG\BeamNG.drive\current\taxidriver_ailog_<timestamp>.jsonl
```

Reproduce the problem, then disable AI manually. Attach that JSONL file together with `beamng.log`, the map, vehicle/configuration, target type, and the visible traffic arrangement. The AI journal is flushed record by record, so it is still useful after a crash. Leave the switch off during ordinary play when detailed telemetry is not required.

Capture a screenshot showing the map route, target, vehicle position and nearby traffic. State whether **Strict GPS route** was enabled. The previous world-space ray/path visualization was removed with the custom predictive controller and is no longer a diagnostic option.

## A saved shift disappeared or cannot be restored

`shiftshistory.json` intentionally retains only shifts with at least one completed ride. After BeamNG's vehicle registry loads, TaxiDriver also deletes history entries whose model/configuration no longer exists. Reinstall the missing vehicle mod before launching TaxiDriver if the configuration should remain selectable. A restore already in progress ignores duplicate clicks until the replacement VM settles.

## Invisible walls or tunnel collisions

TaxiDriver does not create collision geometry and does not change tunnel collision meshes. It reads the road graph, controls navigation/UI, and temporarily controls vehicle inputs only during forced passenger exits. Invisible walls are normally caused by the map, vehicle, cached level data, or another mod rather than TaxiDriver route generation.

## Mod conflicts

Potential conflict areas include mods that replace:

- `freeroam_gasStations.refuelCar`;
- `freeroam_gasStations.onActivityAcceptGatherData`;
- native minimap draw/transform functions;
- ground-marker navigation settings;
- vehicle input events or Vehicle Lua extensions.

TaxiDriver restores borrowed functions conditionally, but wrapper order still matters when multiple mods patch the same global function.

## Logs for bug reports

Use the current-version log:

```text
%LOCALAPPDATA%\BeamNG\BeamNG.drive\current\beamng.log
```

Include:

- game and TaxiDriver version;
- map and vehicle;
- difficulty and Realistic Mode status;
- steps to reproduce;
- relevant lines beginning with `[TaxiDriver]`;
- the matching `taxidriver_ailog_<timestamp>.jsonl` when the issue concerns AI driving;
- whether packed and unpacked copies were present;
- whether Connected phone was active, the LAN URL used (remove its token), and whether TCP port 8085 was free;
- screenshot or short video when the problem is visual.

## Hire buttons are disabled despite sufficient money

Open **Settings → Fleet → Enable fleet management**. Hiring requires this switch to be enabled, enough TaxiDriver wallet money for the configured hiring fee (default $75), and a free driver slot (default limit six). The game Career wallet is not the TaxiDriver wallet.

## Settings appear reset after changing the user folder

Check `beamng.log` or the launcher log for the actual user path. A newly selected empty folder makes both game and mod settings appear new. Restore the intended user folder through the launcher and fully restart the game. In BeamNG 0.39 the launcher's `userFolder` INI setting is the parent of the version folder: for `D:\BeamNG\current\`, the parent is `D:\BeamNG\`. Existing settings remain in their original folder.

## 4.0.3 vehicle and UI changes

Vehicle selection/configuration now suspends TaxiDriver bridge work and waits for the replacement vehicle to settle before resuming scans. Stale callbacks cannot initialize a different vehicle. If an invisible replacement still occurs, include the vehicle/configuration, exact switching steps and fresh logs.

For native map visibility, collapse persistence and navigation-arrow preferences, see [[Navigation and Map Controls]]. For saved fuel and initial-reserve behavior, see [[Realistic Refueling]].

The shift-recovery/flying-vehicle report remains outside 4.0.3's fix scope.

## Current version update checks (5.0.2)

The native entry is `ui/modules/apps/TaxiDriverHUD/app.vue` and `app.json` declares `vue: true`. A remaining Angular entry or old `app.js`/`app.html` usually indicates a duplicate or stale installation. Replace the archive, restart the game completely and verify there is one enabled copy. Both the native HUD and Connected Phone should use revision `513`.

Home preset choices save immediately without starting a shift; full process restart persistence was verified. Stored IDs remain `elementary`, `easy`, `standard`, `professional` and `custom`. Check the active user folder and both `settings.json`/`difficulty.json` if a selection appears lost. Do not delete progress files as an update step.

The native TaxiDriver map is private and can coexist with the stock Navigation app. Incorrect stock-map zoom, callbacks or markers after loading an older archive require checking for duplicate/stale UI and GE files. AI controls are optional; map zoom/follow should remain at the corner with the same 12 px inset when AI is hidden.

Negative shift net income is valid when costs exceed revenue. The 5.0.0 fix retains that loss in current/previous summaries and disk history. Final shift energy uses the last valid value if the vehicle VM is already unavailable. Refuel/repair can cancel if a competing wallet charge makes the service unaffordable before completion.

For AI route or turn-signal reports on 0.40.5, include the vehicle/configuration, map, route and current AI journal. Changed Vehicle Lua requires reloading the player vehicle as well as GE/UI. Indicators are route-derived in manual path mode; legal speed caps and native steering/braking remain active.

## Earth controls or routes are missing

- The blue Earth button appears only on an active Earth level with a supported installed API. Its absence on an ordinary map is expected even if Earth remains installed.
- Start Earth's companion server and wait for a ready vehicle/world. Loading, a disconnected companion and the free camera can disable route actions.
- Search, then select actual returned results before previewing. A search draft alone is not a selected geographic point.
- English names and house numbers depend on the geocoder's data. A city-only result is not evidence that TaxiDriver has a complete address.
- The 1–600 km setting caps random routes, including ordinary Earth orders with Unlimited enabled. Explicit A → B requests have no 600 km cap, but disconnected roads or provider errors can still prevent a route.

See [[Earth Integration]] for the complete workflow.

## Earth map is incomplete, blank or duplicated

Use 5.0.2: it reads Earth's current streamed road graph into a private renderer, refreshes graph changes and shows the compact map while taxi mode is off. The stock Navigation widget can remain visible. The native minimap displays the streamed area; whole-trip remaining distance comes from Earth GPS.

Keep one installed TaxiDriver archive and one TaxiDriverHUD entry in the current UI layout. Two phone panels can be duplicate layout entries; they are not separate Earth and non-Earth editions. Remove an extra widget in the UI Apps editor and save the layout.

The Earth adapter was verified with 1.9.1-beta. If an Earth update changes its installed renderer, capture the versions and fresh log entries rather than replacing the stock map's texture or callbacks.

## Fuel or repair button is missing on a personal route

In 5.0.2, **Refuel** is available in the expanded phone and a fuel icon is available in the compact HUD while a passenger-free route is active. The shortcut opens the combined service form, including Magic Fuel on Earth maps without compatible stations. Stop the vehicle before purchasing; a healthy vehicle may not need repair. Opening/closing the form preserves the personal destination and does not start a taxi shift.

For prices and Realistic Mode behavior, see [[Realistic Refueling]]. For source readability or third-party license questions, see [[Third Party Libraries and Source Review]].
