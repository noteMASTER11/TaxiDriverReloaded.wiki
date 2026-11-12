# Changelog

## 5.0.2 — Earth Maps and Passenger-free Routes

This patch keeps TaxiDriver's Earth map current, adds personal routes without a passenger, and makes fuel and repair services available during those trips. It retains the readable, unminified JavaScript and library documentation introduced in 5.0.1.

### Earth map and compact HUD

- Draw Earth's streamed road network in TaxiDriver's private minimap, with its own utilities, texture and incremental road index. Keep the stock navigation widget independent when both maps are visible.
- Follow replacement and rebased Earth graphs as OSM road data updates. Invalidate the private native road cache when the local node table changes instead of retaining stale or incomplete roads.
- Keep the compact map visible when taxi mode is off. Replace the full-map inactive overlay with a small status badge so it no longer covers the roads.
- Show the current street at the bottom centre of the compact HUD, falling back to the settlement when no street is known. Read Earth's existing location data once per second without extra geocoder requests; clear the label outside Earth.

### Passenger-free Earth routes

- Add a persistent **Without a passenger** checkbox for both **A → B** and **current vehicle → B** routes.
- Personal navigation runs independently of taxi orders: no passenger or cargo, fare, trip penalty or rating change is created by the route itself.
- In A → B mode, guide the vehicle to A first when necessary, then continue to B. Require geographic proximity and low vehicle speed to advance or finish.
- Add a personal-route screen with distance, ETA, progress, map controls and **End route**. Show the destination and progress in the compact HUD as well.
- Preserve a manually selected replacement GPS destination when ending the owned route. Pause progress while Earth is loading and retire the route when leaving Earth.

### Fuel and repair during personal trips

- Restore the **Refuel** button in the phone header and add a fuel-service shortcut to the compact HUD during passenger-free travel.
- Open the combined fuel/repair form without starting a taxi shift, creating a fuel detour or replacing the personal GPS destination. Closing the form returns to the existing route.
- On Earth maps without native stations, use the existing **Magic Fuel** service for the current vehicle. Filling and repairs retain their stopped-vehicle and mutual-exclusion rules.
- Charge normal fuel/repair prices with Realistic Mode enabled; provide free service when it is disabled. Preserve purchased fuel and reject cancelled or stale asynchronous purchase callbacks after closing the form or replacing the vehicle.

### Compatibility and validation

- Target: **BeamNG.drive 0.40.5**; Earth integration verified during development with **BeamNG.Earth 1.9.1-beta**, installed separately with its companion server.
- Release preflight: **80 JavaScript/UI tests passed**, **52 runtime Lua files compiled**, and **43 isolated Lua regression files passed** in the local Lua compatibility runner. The game was closed during publication, so this release preflight does not report a new in-game LuaJIT run.
- Earlier live-game verification compiled the same **52 runtime Lua files** and passed **43 isolated regressions in game LuaJIT**. Live checks covered simultaneous maps, streamed road/street updates while driving, both personal route modes, fuel/repair form access from both window sizes, and preservation of GPS, balance and rating while opening/closing that form.
- Refresh HUD and Connected Phone assets with resource revision **513**. Existing settings, profiles, fuel, progress and histories retain their schemas.
- Earth integration, AI Driver and Connected Phone remain experimental. Earth AI Driver, fleet world jobs, multi-stop/route-changing events and follow-up orders remain outside this integration's supported scope.

### Acknowledgements

Thanks to the maintainer for the map, personal-route and service-access reports and live-game verification. Original TaxiDriver concept credit remains with Incognito; see `CREDITS.txt`. Earth support uses [BeamNG.Earth](https://github.com/tecnagamer/beamng.earth)'s installed API and road renderer.

Release: [TaxiDriver Reloaded 5.0.2](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v5.0.2)

## 5.0.1 — Earth Support and Readable JavaScript

This release adds experimental BeamNG.Earth support and replaces minified JavaScript with readable, unminified code for source review. It includes the native Vue 3 interface and BeamNG.drive 0.40.5 compatibility improvements introduced in 5.0.0, which this release supersedes.

### BeamNG.Earth integration

- Automatically use world routing for ordinary taxi orders on an active Earth map. Hide Earth controls and keep the normal local dispatcher on ordinary maps, even when Earth remains installed and its API is loaded.
- Add the blue Earth routes screen with both arbitrary **A → B** and **current vehicle → B** planning, road-distance and travel-time previews, and a blue **Start trip** button that creates a paid taxi order.
- Provide an explicit **Teleport to A** action with road snapping. Selecting a place or previewing a route does not teleport the vehicle.
- Support city and full-address search through Earth's existing geocoder, including English place names when available. Show pickup/drop-off streets, house numbers and settlements when supplied; enrich order cards asynchronously without delaying their publication.
- Add a persistent **1–600 km** maximum for random Earth routes. Unlimited ordinary order generation uses that configured cap; explicitly chosen A → B routes have no 600 km cap.
- Prioritise cached city/town candidates, mix route distances and issue one asynchronous world-route request at a time. Bound candidate scans, retries, queues and caches; keep distant road geometry out of the regular HUD snapshots and local graph cache.
- Delegate full-route remaining distance and ETA to Earth GPS. Keep geographic stops authoritative when Earth rebases the local world; pause trip timers while Earth is not ready.
- Capture keyboard input in native text fields so typing addresses does not trigger driving bindings. Cancel pending panel work and heartbeats when leaving Earth or losing panel ownership.

### JavaScript deobfuscation and repository review

- Replace the minified Connected Phone JavaScript with a formatted, unminified bundle. Preserve application function names and source-module labels; retain Vue's production configuration and the existing precompiled renderer.
- Include **README.md in the mod archive**, with library versions, purposes, licenses, upstream source links and an explanation of bundled components versus game-provided dependencies and developer-only build/test tools.
- Keep Vue's full MIT license and per-module notices alongside the bundle. Include original HUD modules and the template for inspection; no JavaScript CDN is required.
- Explain that the long strings in `sounds-data.js` are Base64 MP3 media, not encoded executable code. Format that generated data file and add a regression check against reintroducing a minified UI bundle.
- Refresh cached HUD and Connected Phone assets with resource revision **510**.

### Compatibility and validation

- Target: **BeamNG.drive 0.40.5**. Earth integration was tested with **BeamNG.Earth 1.9.1-beta**, installed separately with its companion server.
- Ordinary-map validation on East Coast USA populated **10 local orders with zero Earth route requests**. Earth validation populated **11 world orders**, approximately **53–473 km**, and previewed Krasnodar → Sochi at **292.8 km**.
- Release preflight: **78 JavaScript/UI tests passed**; **51 runtime Lua files compiled** and **41 isolated Lua regression files passed in the running game's LuaJIT**. Live UI checks covered Earth visibility, route previews and a paid-trip start.
- Earth integration remains experimental. Earth AI Driver, fleet world jobs, multi-stop/route-changing events and follow-up offers are not enabled by this integration. This release does not claim full Career support or compatibility with every third-party map or vehicle.
- Existing settings, profiles, progress and histories retain their schemas. AI Driver and Connected Phone retain their experimental status.

### Acknowledgements

Thanks to the maintainer for live-game testing and to the BeamNG Repo moderator for the JavaScript readability feedback. Original TaxiDriver concept credit remains with Incognito; see `CREDITS.txt`. Earth integration uses [BeamNG.Earth](https://github.com/tecnagamer/beamng.earth)'s existing API and providers.

Release: [TaxiDriver Reloaded 5.0.1](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v5.0.1)

## 5.0.0 — Vue 3 and BeamNG 0.40

### UI and maps

- Replaced the Angular entry with a native Vue 3 UI App using the game's runtime and bridge; Connected Phone shares the model, component and precompiled screens.
- Isolated TaxiDriver's native minimap camera, texture, utilities and callbacks so the stock Navigation app can coexist.
- Added four Home difficulty cards and a shared map-corner toolbar with 12 px insets and 8 px group spacing. Optional AI controls leave zoom/follow correctly positioned when hidden.
- Retained the existing visual system and all ten locales; browser resource revision is `502`.

### Difficulty and gameplay

- Relaxed (`elementary`) applies no monetary, rating or cargo-damage penalties. Rush expiry keeps the bonus; old lost-bonus flags do not reduce the effective payout or fast-tip eligibility.
- Easy (`easy`) limits direct fines plus fare reductions to 10% of estimated fare, including rounding and charge-order cases. Completed ratings are at least 4.75; early-exit/abandonment rating reduction is 5% without an additional full-star charge.
- Standard and Hardcore retain stored IDs `standard` and `professional`; Custom sliders and unrelated preferences remain intact. Home selection saves immediately and survives a complete game restart.
- Fuel and repair remain paid services in Realistic Mode. An unfinished unpaid order remains unpaid.

### Routing, AI and reliability

- Bounded dispatcher work with a cooperative time/resume budget; planner-owned road/semantic warmup survives offer-job timeouts. Reused distance data avoids repeated route work during nearest-pickup sorting.
- Updated native route ingress, pickup continuation and handoff for BeamNG 0.40.5 while retaining legal speed caps and native steering/braking.
- Added route-derived T-junction/crossroad indicators with bounded processing, state-change-only electrical commands and cleanup that retains hazard lights.
- Preserved negative net income and last valid shutdown energy, advanced pickup deadlines through fuel detours, and rechecked affordability before timed fuel/repair delivery.
- Added a five-second Connected Phone polling watchdog, stale-reply generations, epoch/deadline reset, nullable full-snapshot cleanup and BFCache-aware lifecycle handling.

### Compatibility and validation

- Target: **BeamNG.drive 0.40.5**. Existing settings, profile, progress, Custom difficulty, fuel/vehicle history, shifts, Fleet, LAN identity and route-cache records are retained.
- Passed **45 JavaScript/UI tests** and **33 local Lua regression files**. Development validation on BeamNG 0.40.5 passed **33 regression files in game LuaJIT** and compiled **45 runtime Lua files**; actual native CEF and a complete game-process restart were checked. The final game-MCP rerun could not connect because the game was closed.
- The .NET LAN self-test was not run because `dotnet` was unavailable. The full Playwright visual suite was not run because browser launch was unavailable under the environment policy. Neither is claimed as passed.
- New in-game AI drives were not part of this audit. Isolated regressions and installed-module checks cover the route/indicator changes; no general FPS improvement is claimed.

The 5.0.0 release download was withdrawn and superseded by 5.0.1. Its [source tag](https://github.com/noteMASTER11/TaxiDriverReloaded/tree/v5.0.0) remains available.


## 4.0.3 — Fuel Persistence and Player Feedback Fixes

This patch addresses player-reported vehicle, navigation, fuel and UI problems on BeamNG.drive 0.39.

### Vehicle and driving fixes

- Suspend vehicle reads and actions throughout vehicle selection/configuration and the replacement settle period. Reject stale callbacks and avoid sending the old shift's cleanup to the newly selected car (#3).
- Capture the driver's gearbox behavior before native AI switches modes. Passenger stops temporarily hold Realistic behavior so held braking cannot become Arcade reverse throttle, then restore the driver's mode (#6).
- Reject newly generated and cached pickup, intermediate-stop and drop-off locations under tunnel ceilings or other static cover. Routes may still pass through tunnels (#10).

### Fuel and energy

- Save remaining fuel and charge by stable vehicle identity and restore them when a later Realistic Mode shift starts, instead of resetting purchased fuel.
- Add **Starting fuel** in Gameplay settings: **5–30%**, default **5%**, for combustion tanks without a saved record. Electric vehicles retain their initial **30%** charge.
- Store energy separately in `settings/TaxiDriver/fuel.json`: Career uses profile plus inventory ID; Free Roam uses model plus parts configuration. Saved records take precedence over the initial-fuel slider.

### Navigation and UI

- Respect the game's existing floating-arrow and ground-marker preferences when TaxiDriver route guidance is enabled.
- Preserve minimized and button-only views across native HUD recreation within the same game UI session.
- Hide the native TaxiDriver UI and minimap while vanilla map, delivery and other non-driving screens own the UI.
- Keep native app corners consistently rounded.
- Add map dragging, **+ / −** zoom and **◎** follow/reset in native and Connected Phone views, including Fleet.
- Fix the initial native-route query to satisfy BeamNG's Lua callback-expression contract.
- Refresh Connected Phone assets to revision `403`; translate the new controls in all ten UI languages.

### Compatibility and scope

- Target: **BeamNG.drive 0.39**. Existing settings, profiles, progress, shift history, Fleet and LAN records remain compatible with `4.0.2`.
- Fuel saved before this feature existed cannot be reconstructed; a vehicle without a fuel record uses the configured initial reserve once.
- Fuel checkpoints cover TaxiDriver's Realistic Mode tracking. Career identity separation does not imply full Career gameplay support.
- Free Roam cars with the same model and parts configuration share a fuel record. The covered-stop filter can also exclude stops beneath bridges or awnings.
- Shift recovery/flying-vehicle reports, initial passenger opinion, voice navigation, an iPad redesign and a decorative phone frame are outside this patch.

### Acknowledgements

Thanks to [TheBiggestNerd2014](https://github.com/TheBiggestNerd2014) for the UI, fuel, map and tunnel feedback in [#10](https://github.com/noteMASTER11/TaxiDriverReloaded/issues/10), to the reporters of [#3](https://github.com/noteMASTER11/TaxiDriverReloaded/issues/3) and [#6](https://github.com/noteMASTER11/TaxiDriverReloaded/issues/6), and to the player who supplied the detailed private fuel/navigation/UI report.

Release: [TaxiDriver Reloaded 4.0.3](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v4.0.3)

## 4.0.2 — Repair Services, AI Hand-back and Brazilian Portuguese

### Vehicle repair

- Added damage-based repair at physical gas stations and Magic Fuel, with timed progress, Realistic Mode pricing, free non-realistic repair, and shift cost accounting.
- Replaced the crash-prone vehicle reload with BeamNG 0.39's in-place sandbox repair path.
- Preserved the active shift and pre-repair fuel or battery level across the expected physics reset.
- Prevented repair and refueling from running at the same time in both UI and Lua.

### AI Driver

- Fixed parking failure paths that could leave AI Driver unavailable until a vehicle reset.
- Manual disable now returns control immediately and restores brake, parking-input, and gearbox state; route-ending transitions still park the stopped vehicle.
- Added a 12-second native route-request watchdog and accepted same-session parking commands after failed route revisions.
- Removed temporary gearbox diagnostic logging after the faults were isolated.

### UI and localization

- Added Brazilian Portuguese (`pt-BR`) across the UI and Fleet world labels.
- Restored full-map widget occlusion and fixed the BeamNG 0.39 rectangle around the moving player arrow with a scale-synchronized one-shot texture clear. Normal dirty-region rendering remains active between zoom changes, and minimized mode does not incur forced clears.
- Bumped Connected Phone assets to revision `402`.

### Acknowledgements

- [JamDaBam](https://github.com/JamDaBam): original repair implementation and verification in [PR #2](https://github.com/noteMASTER11/TaxiDriverReloaded/pull/2), plus the AI parking/gearbox/route-timeout investigation in [issue #5](https://github.com/noteMASTER11/TaxiDriverReloaded/issues/5).
- [SweetRlk](https://github.com/SweetRlk): Brazilian Portuguese translation from [issue #7](https://github.com/noteMASTER11/TaxiDriverReloaded/issues/7).

Release: [TaxiDriver Reloaded 4.0.2](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v4.0.2)

## 4.0.1 — Connected Phone Map and LAN Reliability

This patch restores the Connected Phone map on BeamNG.drive 0.39 and adds a manual LAN-address fallback for platforms where BeamNG cannot enumerate a usable private adapter.

### Connected Phone map

- External-phone mode is identified explicitly by its dedicated bootstrap rather than relying only on BeamNG's `beamng.ingame` flag.
- Map delivery now uses revision-aware polling over `bngApi.engineLua`, replacing custom `guihooks.trigger` events that BeamNG 0.39 no longer delivered to the external browser.
- Every visible-map poll returns vehicle position and heading. Roads, terrain metadata, and the active route are returned only when their revisions change.
- Eco, Balanced, and Smooth poll at 2 Hz, 4 Hz, and 8 Hz respectively; canvas rendering retains its existing quality-specific frame cap.
- The native in-game phone map remains on its existing renderer.

### LAN fallback

- Added an optional persistent **Manual LAN IP** field for affected platforms, including native Linux configurations where automatic adapter discovery is unavailable inside BeamNG's sandbox.
- Manual values must be private IPv4 addresses assigned to the computer and pass the existing bind test. Invalid values fall back to automatic discovery.
- Fixed the lazy optional LAN wrapper so the manual address can be queued before the bridge loads without crashing the core mod.

### Compatibility

- Target: **BeamNG.drive 0.39**.
- Existing `4.0.0-rc` settings and saved gameplay data remain compatible.
- External UI cache revision: `401`.
- AI Driver and other gameplay systems are unchanged from `4.0.0-rc`.

### Acknowledgements

Special thanks to [JamDaBam](https://github.com/JamDaBam) for diagnosing, implementing, and testing the Connected Phone polling repair in [PR #4](https://github.com/noteMASTER11/TaxiDriverReloaded/pull/4), and for contributing the validated manual LAN-address fallback in [PR #1](https://github.com/noteMASTER11/TaxiDriverReloaded/pull/1). These fixes made 4.0.1 possible.

Release: [TaxiDriver Reloaded 4.0.1 — Connected Phone Map and LAN Reliability](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v4.0.1)

## 4.0.0 RC — New Driver UI and BeamNG 0.39 AI Engine

This release candidate completes TaxiDriver's compatibility pass for BeamNG.drive 0.39 and replaces both the driver-facing visual system and the experimental player AI architecture.

### Driver UI

- Rebuilt the native and Connected Phone layouts with a compact high-contrast black, white, and BeamNG-orange visual system.
- Reduced the native default to 340 × 650 px and supported minimum to 300 × 500 px at 100% scale.
- Replaced nested card borders with neutral surfaces, spacing, and intentional dividers while restoring visible control affordances and modal depth.
- Added bounded screen/control animations, a one-time `New shift` sheen, and reduced-motion behavior.
- Added extreme-value audits for 193 shifts, long localized names, six-digit counters, large currencies/distances, HiDPI, and 180% scaling.
- AI Driver is disabled by default, requires an experimental warning confirmation, hides all route controls while off, and now keeps its master switch visually synchronized with the Lua runtime.

See [[Driver UI Design]] for the visual, fit, contrast, and motion contracts.

### BeamNG 0.39 AI Driver engine

- Added an asynchronous adapter for BeamNG 0.39's route service with generation cancellation, legal target-edge orientation, protected approach nodes, short bounded start-path trimming, and a bounded graph-path fallback.
- Kept BeamNG stock AI authoritative for steering, throttle, braking, lane following, traffic lights, and ordinary avoidance.
- Added a bounded 50–200 ms traffic supervisor for smooth following, predicted collision corridors, confirmed threats, static clearance, guarded overtaking, and emergency evasion when braking is insufficient.
- Restricted overtaking to a checked same-direction passing lane with safe front/rear gaps, road width, junction distance, and static clearance.
- Prevented ordinary opposing traffic on bends and clear static rays from causing false repeated braking.
- Changed arrival to a full-stop target with only a 0.5 km/h wheel-speed sensor tolerance.
- Added a confirmed parking lifecycle: Park for automatics, Neutral for manuals, parking brake for both, then native AI shutdown.
- Passenger pickup now uses a 10-metre logical trigger without the walking dummy or horn sequence.

See [[AI Driver Engine 0.39]] for architecture, route planning, threat gates, performance limits, profiles, diagnostics, and known limitations.

### Navigation and order queue

- Restored BeamNG 0.39 route arrows, the in-world destination marker, and stable orange minimap vehicle rendering.
- Fixed the post-80%-progress proposal queue so an expired or dismissed card schedules another offer instead of disabling all later proposals.
- Added a sequential UI regression test for multiple expiring and replacement offers.

### Compatibility

- Target: **BeamNG.drive 0.39**.
- Existing `3.4.2-rc` settings and persistent gameplay records remain compatible.
- External UI cache revision: `400-rc`.
- AI Driver remains experimental and is intentionally published in an off-by-default state.
- LuaJIT compiled all 41 Lua source/test files, 355 responsive UI states passed, LAN HTTP/WebSocket self-tests passed, and the required 62-entry archive was verified.

### Acknowledgements

Thank you to the BeamNG developers for the official MCP server in BeamNG.drive 0.39. It enabled rapid AI-assisted in-game control, log inspection, UI verification, and repeatable mod test runs, dramatically reducing the release feedback cycle.

Release: [TaxiDriver Reloaded 4.0.0 RC — New Driver UI and BeamNG 0.39 AI Engine](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v4.0.0-rc)

## 3.4.2 RC — Parked AI and Resilient Route Cache

This patch release addresses native AI remaining active after route-ending events and protects dispatcher availability from malformed semantic map data.

### AI route-ending behavior

- A verified final `Route Done` now enters BeamNG's native `stop` mode.
- The vehicle completes braking, applies the parking brake, restores its normal gearbox mode, and disables AI.
- Passenger cancellation, no-show, passenger collision, and every other transition back to dispatcher search use the same parked handoff.
- TaxiDriver releases any temporary pickup forced-stop input while preserving the native parking sequence.

### Dispatcher route persistence

- Dispatcher search immediately creates a per-map JSON file below `settings/TaxiDriver/route_cache`.
- Every offer shown in the regular pool or floating next-order card is stored with pickup, optional stops, destination, per-leg distances, type, timing, and fare metadata.
- Histories are schema-validated, endpoint-deduplicated, and bounded to 96 complete routes per map.
- If live generation fails, TaxiDriver restores a compatible cached passenger or delivery offer, assigns a fresh ID, and refreshes pickup distance when the live graph remains available.
- JSON follows BeamNG's active user folder when it has been moved through the Launcher.

### Fault isolation and validation

- Trigger, Sites, parking-spot, and POI failures are contained independently.
- Stock `Route` distance failures use a protected graph-path fallback.
- New stop discovery retains an in-memory road-edge fallback independent from semantic map modules.
- Passed LuaJIT gameplay combinatorics, 357 responsive UI states, Lua 5.1 syntax validation, archive inspection, and installed-artifact hash verification.
- Existing `3.4.1-rc` persistence remains compatible. Browser UI cache revision remains `341-rc`.

Release: [TaxiDriver Reloaded 3.4.2 RC — Parked AI and Resilient Route Cache](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v3.4.2-rc)

## 3.4.1 RC — Native AI Driver and Dynamic Events

This release candidate contains every change made after `3.4.0-beta`.

> **Experimental AI notice:** AI Driver remains an entertaining adapter around BeamNG's built-in vehicle AI. Map graphs, vehicle controllers and traffic behavior can still produce imperfect decisions.

### Native AI Driver

- Replaced active use of the predictive free-space planner, local A* bypass, reverse recovery and custom steering controller with native `ai.driveUsingPath`.
- Added a strict player-vehicle identity boundary and disabled native traffic safe-teleport for the player's car.
- Added legal directed-edge target approaches that cannot immediately reverse through the opposing lane.
- Added **Strict GPS route**, independent from driving presets, to follow the exact displayed ground-marker node sequence.
- Recalculating the GPS route now refreshes an active strict route.
- Filtered coordinate-only ground-marker entries before native waypoint serialization.
- Native `Route Done` is accepted only inside the physical target radius; early completion causes an immediate bounded current-position replan.
- Simplified presets and Custom settings to native aggression, following time, minimum gap, braking, traffic wait, speed-limit compliance and lane discipline.
- Removed the obsolete world decision-visualization setting.

### Traffic guard and pickup

- Added `taxiDriverStockAiObserver`, a speed-only safety layer that leaves steering to BeamNG.
- Added smooth following with configurable time/minimum gaps, stopping-distance compensation and jerk-limited speed caps.
- Added steering-arc traffic prediction for vehicles entering the swept path during a turn.
- Full emergency braking is reserved for critical TTC or physically excessive required deceleration.
- Added target-aligned final braking.
- AI passenger pickup now requires a full stop inside seven metres, emits two 600 ms horn pulses, waits for boarding and only then starts the passenger route.
- Physical passenger and cargo props use BeamNG's unicycle and small cardboard box with a safe logical fallback.
- Hitting the passenger cancels the order, records the incident and applies a major fine.

### Random Events and history

- Added independent enable switches and 0–100% probabilities for every Random Event.
- Added passenger no-show, VIP/quiet ride, forgotten item and temporary reroute.
- Added an opt-in native police inspection with installed-content selection, asynchronous preload, 500–600 m activation, pursuit flow and a possible administrative fine.
- Police inspection is disabled by default and requires a load-stall warning confirmation.
- Reviews now expand into trip records containing outcome, fare, date, penalties and Random Event history.

### Fleet and runtime

- The Fleet button remains available as `F 0` during an active personal shift so hiring is always reachable.
- Fleet map labels and controls remain CEF overlays above the native map.
- Every hired vehicle now receives a reduced-rate traffic guard: 200 ms and six curved samples versus the player's 100 ms and twelve.
- Fleet route/traffic state remains isolated per worker and never depends on the player's position.
- Extracted native map ownership, dynamic zoom, occlusions and navigation restoration into `navigationUi.lua`.
- Reduced `taxiDriver.lua` from 4,199 to 4,026 lines and from 179 to 166 main-chunk locals.

### Validation

- Passed Lua combinatorics for native/strict-GPS routing, premature completion, traffic safety, physical pickup, event/police lifecycle, Fleet routing/economy and 500 deferred respawns.
- Passed 357 responsive native/Connected Phone UI states across all localizations and HiDPI.
- Built and verified a deterministic 59-entry archive.
- Existing `3.4.0-beta` saves remain compatible.
- UI cache revision: `341-rc`.

## 3.4.0 Beta — Runtime Stability and Compact UI

This cumulative prerelease contains every change made after `3.3.1-beta`.

### In-game UI

- Added full, compact-map, and button-only stages to the native UI App.
- Added separate minimize and super-minimize controls with proper SVG icons and spacing.
- Added a collapsed-state attention indicator for new queued orders and notifications without forcing the app open.
- Every UI App session starts in the full interface; the Connected Phone layout remains independent.
- Fixed the Vehicles history sort menu so its options render above vehicle cards.

### Runtime architecture and stability

- Reduced `taxiDriver.lua` to 174 top-level locals and extracted ride rules, offer planning, Vehicle Bridge guards, fault boundaries, and optional LAN loading.
- Added per-subsystem protected updates and independent teardown cleanup. One optional service failure no longer aborts the rest of the game tick.
- Added generation-checked asynchronous vehicle callbacks and re-resolution of the current object after Vehicle Config, reset, replacement, or level lifecycle changes.
- Routed dashboard energy, Realistic Mode setup, cheat fuel/charge assignment, paid refueling, Magic Fuel, and shift restoration through the guarded bridge.
- Fixed AI completion callbacks that could receive a missing vehicle.
- Removed the unused telemetry reset entry point while preserving Vehicle Config suspension and lazy stable-VM refresh through `vehicleScanGuard`.

### Performance and lifecycle

- Periodic HUD updates now build scalar partial patches; offers, shifts, Fleet, garage previews, and settings are rebuilt only after explicit state changes or collection dirty events.
- Fixed Fleet dirty-state consumption so collection changes are neither repeated forever nor lost between HUD intervals.
- Connected Phone is now an optional lazy service and cannot prevent core taxi gameplay from loading.
- Road-network export runs in a coroutine that yields every 500 links and rejects stale level builds.
- Split normal collision and exact-approach raycasts into independent fixed 50 ms clocks, removed FPS-dependent braking scans, and reused one nearby-object snapshot per pass.
- Filtered extended reset logging to the player and active TaxiDriver vehicle.
- Scoped the native-AI route observer to active route watching and restores the original GUI hook afterward.
- Stops heartbeat and LAN work at early UI or mission shutdown and restarts sharing safely for the next mission.

### Localization and validation

- Applied the second native-speaker Simplified Chinese revision and added collapse/restore labels in all supported languages.
- Passed Lua syntax validation, gameplay combinatorics including 500 deferred respawns, 343 responsive locale/HiDPI UI states, and LAN HTTP/WebSocket proxy tests.
- Existing `3.3.1-beta` settings, progress, vehicle history, shift history, Fleet data, and LAN identity remain compatible.
- UI cache revision: `340-beta`.

Release: [TaxiDriver Reloaded 3.4.0 Beta — Runtime Stability and Compact UI](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v3.4.0-beta)

## 3.3.1 Beta — Lightweight Fleet Routing

This focused prerelease separates hired Fleet drivers from the experimental predictive AI Driver used by the player's vehicle.

### Fleet architecture and performance

- Replaced a full predictive/spatial AI supervisor per hired vehicle with a lightweight worker using BeamNG's native `ai.driveUsingPath`.
- Removed per-Fleet-worker scene scans, spatial sensor fans, local A* searches, parked-vehicle tracking, exact-approach controllers, and gearbox overrides.
- Kept the player's predictive AI Driver unchanged and isolated from Fleet route decisions.
- Staggered 250 ms employee monitoring across four update phases to prevent all workers checking on the same simulation tick.
- Preserved persistent hired vehicles, purple map/world markers, assignments, wages, owner share, and operating statistics.

### Route recovery

- Rebuilds failed routes from the employee's current road segment and removes already passed nodes instead of sending the vehicle back toward the route origin.
- Validates native `Route Done` against the physical target before accepting arrival.
- Uses a minimum 45-second no-progress window, at most three replans, and safe job abandonment/replacement when a destination remains unreachable.
- Added Lua combinatorics for native route dispatch, passed-node trimming, current-segment replanning, bounded recovery, and manager failure hand-off.

Existing 3.3.0 Beta settings, progress, Fleet records, vehicle history, and shift history remain compatible. UI cache revision: `331-beta`.

Release: [TaxiDriver Reloaded 3.3.1 Beta — Lightweight Fleet Routing](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v3.3.1-beta)

## 3.3.0 Beta — Predictive Routing and Spatial AI

This cumulative prerelease contains every change made after `3.2.0-beta`, including the Connected Phone reliability changes first published in 3.2.1 Beta.

> **Experimental AI notice:** AI Driver is still a gameplay experiment around BeamNG's native vehicle AI. Predictive routing and spatial recovery reduce several visible failure modes but cannot guarantee human-level behavior on every map, vehicle, or traffic layout.

### Predictive routing

- Added early final-entrance planning at up to 75 m from passenger, cargo, stop, and refueling triggers.
- Evaluates all nearby drivable access edges, both graph start nodes, both access endpoints, and an exact local suffix into the physical trigger.
- Rejects graph candidates that initially run backwards, jump away from the active native route, or exceed the early 10/16 m cross-track envelope.
- Selects the shortest complete graph-prefix plus local-suffix route; local score and clearance break only near-equal costs.
- Added lower-bound ordering and branch-and-bound pruning for access candidates.
- Densifies the selected route to a maximum four-metre waypoint spacing and derives the controller timeout from path length.
- Tightened physical arrival to a 0.7–0.8 m completion radius and retained explicit verification after native `Route Done`.

### Spatial perception and recovery

- Replaced narrow world-horizontal sensing with vehicle-aligned 180° forward and reverse fans sampled every 10 degrees.
- Added five full-width static probes per direction/path segment to catch chargers, posts, fences, and other thin edge obstacles.
- Added pitch/roll-aware rays plus ground height, step, slope, and cross-slope checks; traversable pavement can participate in a bypass while unsafe geometry is rejected.
- Merged map traffic with all scene vehicles and temporarily tracks nearby parked cars that BeamNG normally omits from `map.objects`.
- Added a bounded local A* graph over seven distance rings and 24 directions when a smooth minimum-offset bypass is insufficient.
- Expanded reverse-space planning and live rear-path rescanning for collision-checked 3–6 m escape maneuvers.
- Corrected the conversion between geometric left/right and BeamNG steering-input sign for forward and reverse recovery.
- Added curved trajectory collision checks, progressive/emergency braking, and rapid 1.5-second static-contact recovery.
- Fixed TaxiDriver's own safety-input override prematurely releasing a collision hold.

### AI visualization and logs

- Added a persisted **Visualize AI decisions** setting, disabled by default.
- Draws clear/blocked sensor rays, rejected/feasible paths, surface samples, spatial-graph nodes, selected waypoints, and planner status in world space.
- Strategic perception refreshes every 330 ms while rendering uses the cached result.
- Expanded AI JSONL records with graph/access nodes, route/local costs, candidate counts, waypoint no-progress state, and reverse fan/trajectory clearance.

### Queued-order fail-safe

- Added an explicit close button that dismisses the displayed proposed next order.
- Added a dedicated phase-independent Lua expiry guard using real time, including while Vehicle Config suspends normal gameplay updates.
- Clamps corrupt timers and closes stale offers safely.
- Added a browser-side monotonic deadline that stale HUD packets cannot extend.
- Added the new dismissal and visualization strings to all nine localizations.

### Connected Phone since 3.2.0

- Added ranked Windows private-IPv4 discovery, bind validation, physical-adapter preference, VPN/virtual penalties, clean `lan.json` creation, and structured diagnostics.
- Replaced the blank QR failure state with an actionable localized diagnostic.
- Uses BeamNG's native LAN listener when reachable and falls back to a bounded non-blocking LAN-to-loopback byte proxy when the game exposes only `127.0.0.1`.
- Added a live phone simulator covering the external HTML/assets, `bng-ext-app-v1` WebSocket, heartbeat, and authoritative `TaxiDriverHUDState` response.
- Incorporated 156 native-speaker Simplified Chinese corrections while preserving newer keys.

### Validation

- Expanded Lua combinatorics for graph/reference alignment, candidate ordering, sensor coverage, footprint/surface checks, parked vehicles, steering direction, reverse/static recovery, offer expiry, and 500 deferred respawns.
- Verified 343 responsive UI states across both surfaces, all nine locales, compact/full layouts, and DPR 2 HiDPI.
- Passed LAN HTTP/WebSocket checks and deterministic 49-entry packaging.
- Existing 3.2.0/3.2.1 Beta settings and progress remain compatible. UI cache revision: `330-beta`.

Release: [TaxiDriver Reloaded 3.3.0 Beta — Predictive Routing and Spatial AI](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v3.3.0-beta)

## 3.2.1 Beta — Connected Phone Reliability

This patch contains every change made after `3.2.0-beta`.

### Connected Phone networking

- Replaced the loopback proxy path with BeamNG's native all-interface External UI listener.
- Added ranked IPv4 discovery from BeamNG adapter data, the native server result, the Windows route-selected socket, Winsock hostname resolution, and a previously confirmed address.
- Added RFC1918/CGNAT validation, real bind checks, physical-adapter preference, and penalties for common VPN, Hyper-V, VirtualBox, VMware, tunnel, Bluetooth, and other virtual interfaces.
- Added a Windows 10/11 fallback for systems where BeamNG reports only `127.0.0.1`: LuaSocket resolves the computer hostname through Winsock and evaluates every returned IPv4.
- Persisted `lan.json` only after a usable address and server have been confirmed.
- Added structured `native_server_started`, `adapter_discovery`, `hostname_discovery`, `route_discovery`, `address_candidate`, and `address_selected` diagnostics.
- Replaced the empty white QR square on failed startup with a localized **Local server unavailable** state and the underlying diagnostic message.
- Confirmed clean discovery with no pre-existing `lan.json`: `192.168.93.143` was selected over the Hyper-V address `172.25.192.1`, and the phone connected successfully.

### Localization and documentation

- Incorporated 156 native-speaker corrections to the Simplified Chinese interface while preserving keys introduced after the contributed locale revision.
- Added a plain-language BeamNG Repository description covering supported gameplay modes, physical cargo mass, shifts, AI driving, fleet operations, refueling, persistence, and diagnostics.
- Updated the runtime documentation for native LAN listening and the dedicated `networkAddress.lua` selector.

### Validation

- Passed LAN address-selection combinatorics, Lua syntax verification, and HTTP/WebSocket subnet transport checks.
- Verified 343 responsive UI states across the in-game UI App, Connected Phone, all nine locales, and DPR 2 HiDPI rendering.
- Passed deterministic 48-entry package validation. Existing 3.2.0 Beta settings, progression, fleet, vehicle, and shift data remain compatible.

Release: [TaxiDriver Reloaded 3.2.1 Beta — Connected Phone Reliability](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v3.2.1-beta)

## 3.2.0 Beta — Fleet Operations

This prerelease contains every change made after `3.1.1-rc`.

### Fleet gameplay

- Added **My Fleet** to the start screen and active-route map overlay.
- Added separate garage spawning and recruitment of existing traffic cars.
- Added one independent TaxiDriver AI worker per hired vehicle, with passenger/cargo assignments and Careful, Standard, or Fast background-driver presets.
- Added hiring fees, ten-minute wages, configurable owner share, maximum driver count, and insufficient-funds suspension.
- Added persistent fleet totals and per-vehicle statistics in `fleet.json`.
- Added a live fleet screen with job state, speed, progress, distance, controls, player-centered map, purple markers, and access during the player's own route.
- Added localized nearby world labels with a configurable 50–1,000 m range.
- Added full fleet interface and settings translations for all nine languages.

### AI logging and reliability

- Added an opt-in streaming `taxidriver_ailog_<timestamp>.jsonl` journal from AI activation until manual deactivation/session shutdown.
- Added route/target snapshots, graph progress, signal and lead state, speed caps, controller inputs, gearbox/ignition changes, recovery, collision safety, and damage records.
- Added route-segment projection plus curve/junction look-ahead speed caps.
- Added temporal and collision-ray validation for lead vehicles.
- Added a startup preflight and improved repeated-stuck escalation through controlled forward creep or rescanned reverse escape.

### Validation

- Expanded Lua combinatorics for fleet presets, job combinations, hiring sources, economics, lifecycle, persistence, AI logging, recovery, and 500 deferred respawns.
- Verified 343 responsive UI states across both surfaces, all nine locales, compact/full layouts, and HiDPI.
- Passed LAN HTTP/WebSocket transport tests and deterministic 47-entry package validation.
- Bumped the UI asset revision to `320-beta`; existing 3.1.1 RC settings and progress remain compatible.

Release: [TaxiDriver Reloaded 3.2.0 Beta — Fleet Operations](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v3.2.0-beta)

## 3.1.1 RC — Experimental AI Driver Tuning

This release candidate contains every change made after `3.1.0-beta`.

> **Experimental AI notice:** the AI driver remains a little clumsy and is provided mainly for fun. It is an experiment built around BeamNG's native vehicle AI, with an additional TaxiDriver supervisor that tries to make the built-in behavior more sensible in a visible passenger, delivery, and refueling scenario. It is not intended to behave like a production autonomous-driving system on every map, vehicle, junction, or traffic layout.

### Presets and settings

- Added **Modest Novice**, **Cautious Driver**, **Balanced**, **Assertive**, **Mad Racer**, and **Custom** AI profiles.
- Ready-made profiles apply all driving, rule, maneuver, and recovery parameters together. Manual controls appear only for **Custom**.
- Split traffic-rule obedience into independent **Obey speed limits** and **Obey traffic signals** switches.
- Added a nested **Maneuvers and recovery** section for overtaking, lane-change clearance, oncoming-lane recovery, reverse recovery, recovery-attempt count, and exact-approach speed.
- Existing 3.1.0 Beta settings migrate to **Custom** without losing values; new installations default to **Balanced**.
- Added the new settings to all nine interface localizations.

### Recovery and collision checks

- Added rear-facing collision-fan planning across multiple steering angles.
- When no forward angle is available, AI can reverse 3–6 metres through the clearest rear corridor and then recalculate its minimum-offset forward bypass.
- Rear geometry and nearby vehicles are rescanned during the escape; a newly blocked path aborts and brakes.
- Added a configurable maximum recovery-attempt count so an unsuccessful AI stops for player intervention instead of repeating aggressive maneuvers indefinitely.
- Lane-change safety margin now scales required clearance both ahead and behind; exact-approach speed is independently configurable.

### Powertrain and waiting behavior

- Made Arcade gearbox selection idempotent and persistent for the current vehicle session.
- Removed direct gear-index manipulation so BeamNG Arcade remains responsible for clutch and direction selection.
- Stopped vehicles now remain in Drive under the service brake rather than cycling Drive/Neutral at traffic lights and slow queues.
- Added a parking-brake-protected handoff from Neutral/Reverse to forward motion and improved startup holding while ignition and powertrain state settle.

### Refueling

- Removed automatic low-energy fuel detours from AI mode.
- Low fuel or charge no longer interrupts or redirects a route on its own.
- Refueling now begins only after the player presses **Refuel**. AI can then be enabled explicitly on the fuel-route screen.
- Creating a fuel route releases the previous AI route, leaving the handoff decision to the player.

### Testing and compatibility

- Expanded Lua combinatorics for rear-fan planning, blocked reverse paths, Arcade idempotence, Drive holding, preset migration, independent rule combinations, and all recovery-setting bounds.
- Added functional checks for atomic presets, Custom-only controls, and the nested settings expander.
- Verified 301 responsive states across both UI surfaces, all nine locales, compact/full layouts, and HiDPI rendering.
- Kept the deterministic 44-entry archive and bumped the asset revision to `311-rc`.
- Existing 3.1.0 Beta persistence remains compatible.

## 3.1.0 Beta — Shift Memory and AI Driver

### Restorable shifts

- Added `shiftshistory.json` and a focused `shiftHistory.lua` service.
- Added previous-shift selection on the start screen and in the Driver Profile **Shifts** tab.
- Stored vehicle model/configuration, preview, fuel/charge state, ride totals, AI rides, income, costs and rating.
- Added 60-second active snapshots plus lifecycle saves so normal game shutdown does not require a finish button.
- Restoring a shift replaces the current vehicle and reapplies its compatible fuel/battery percentages after the replacement VM settles.
- Excluded zero-ride sessions, capped/sanitized history, and removed configurations whose vehicle mod is no longer installed.

### AI driver

- Added an AI control overlay to trip and refueling maps in both UI surfaces.
- Added a route supervisor for passenger pickup, stops, destination, cargo and fuel phases around BeamNG's native vehicle AI.
- Added aggression, following gap, braking, stuck-delay, traffic-rule, overtaking and oncoming-recovery settings.
- Added speed-dependent lead following, emergency-gap handling and automatic release when traffic clears.
- Added same-direction multi-lane overtaking with road metadata, clearance checks, cooldowns and turn signals.
- Added red/yellow signal decisions, stop-line commitment and intersection-exit priority.
- Fixed ordinary traffic-light queues entering permanent `Watching for clear lane`: the lane and lead are now rescanned, and route/speed control is restored immediately after traffic moves.
- Added immediate native `Route Done` observation and physical-distance validation instead of trusting road-node completion.
- Added exact low-speed final approach into order/fuel trigger volumes.
- Added repeatable engine-start requests and temporary Arcade gearbox control, with short stops held in Drive and the previous gearbox behavior restored afterward.

### Adaptive recovery and collision safety

- Added `autopilotPerception.lua` to measure the road, obstacle dimensions, boundaries, traffic and both bypass sides.
- Replaced fixed lateral recovery with the smallest collision-free seven-point smooth path.
- Added projected-traffic checks along the complete bypass corridor.
- Added lazy Vehicle Lua `taxiDriverAutopilotRecovery.lua` for exact approach, bypass steering, indicators and completion callbacks.
- Added three-wide straight/curved trajectory rays against dynamic oriented vehicle boxes and static geometry.
- Added progressive comfortable braking and immediate emergency braking from distance, closing speed and time-to-collision.

### Energy-aware orders

- Added critical-energy thresholds of 5% for combustion vehicles and 15% for EVs.
- Before pickup/loading, AI inserts the normal priority fuel detour without cancelling the accepted order.
- Passenger/cargo trips already underway are not interrupted; refueling waits until order completion.
- Maps without a compatible station stop and open Magic Fuel for player input.
- Kept the AI control accessible above the refueling map.

### Profile and interface

- Recorded AI use per order and exposed it in reviews, shifts, per-vehicle history and a cumulative Profile Analytics counter.
- Separated customer/order score from resulting profile rating with colored comparison states.
- Made review page size depend on actual available height and measured regular/AI row heights; recalculation covers resize, scale, locale, tab and data changes.
- Added **Unlimited route length**, removing the standard 25 km maximum while retaining the minimum and validation rules.
- Added complete Simplified Chinese localization, bringing the UI to nine languages.
- Added responsive shift cards, preview loading and restore progress.

### Architecture and verification

- Kept shift persistence, AI supervision, perception and Vehicle Lua recovery in focused modules outside the LuaJIT-sensitive main chunk.
- Updated cache revision to `310-beta` and deterministic packaging to 44 verified entries.
- Passed **301 responsive UI states** across nine locales, both UI surfaces, compact/full layouts, 80–180% scaling and DPR 2 HiDPI.
- Expanded Lua combinatorics for shift restoration, route limits, AI settings/phases, signals, queues, following, overtaking, early `Route Done`, adaptive bypass, trajectory rays, powertrain/gearbox behavior and 500 deferred vehicle respawns.

The release remains a prerelease while AI behavior is tested across more maps, traffic configurations, powertrains and community vehicles. Existing 3.0.0 Beta persistence remains compatible.

## 3.0.0 Beta — Runtime, Connected Phone, and Diagnostics Overhaul

This prerelease contains every change made after `2.25.1`.

### Connected Phone performance

- Added independent external-map and terrain-layer switches.
- Added Eco (6 FPS / 0.5 s telemetry / 1× DPR), Balanced (15 FPS / 0.25 s), and Smooth (30 FPS / 0.125 s) quality modes.
- Replaced continuous canvas repainting with movement-, heading-, route-, speed-, and camera-driven rendering.
- Added idle-frame suppression and stopped rendering while the map view is not visible.
- Replaced repeated complete HUD documents with compact field-level patches while a phone is connected.
- Increased heartbeat tolerance from 3.5 to 8 seconds for mobile-browser timer throttling.
- Added cache revisions to external HTML, CSS, scripts, and localization requests.

### Synchronization fixes

- Added HUD epochs, revisions, and `baseRevision` validation.
- Clients now reject missed, delayed, duplicated, and out-of-order patches and request a full snapshot automatically.
- Fixed the in-game app remaining on an accepted-offer screen after Connected Phone entered the trip.
- Fixed the phone map drawing one frame and then freezing while the vehicle moved.
- Made Lua's trip phase authoritative so hiding the game CEF layer cannot freeze the independently visible phone.
- Added explicit external view/visibility reporting and revision-aware client heartbeats.
- Prevented older periodic packets from reverting freshly changed settings, toggles, or language.

### Vehicle Config performance

- Removed TaxiDriver telemetry and cargo extensions from BeamNG's automatic Vehicle Lua directory.
- Telemetry and cargo support now load only while needed and unload when inactive.
- Added a Vehicle Config guard that suspends the Angular root, minimap, scans, telemetry, cargo, and energy work before BeamNG rebuilds the vehicle VM.
- Added a 1.5-second settle period and generation checks before deferred vehicle-side work resumes.
- Prevented stale VM callbacks from overwriting the current vehicle.
- Treats live part changes on the same BeamNG object as the same vehicle-history entry.
- Prevented repeated detail scans, JSON writes, odometer jumps, and profile-row recreation during part changes.

### Cheat Zone and logging

- Added a 0–100% tank/battery control using the exact BeamNG energy-storage setter used by Realistic Mode.
- Fixed the range control transmitting a stale Angular value; **Set** now reads the actual HTML slider value.
- Updated rating assignment to re-rate all completed rides across profile totals, reviews, rating history, vehicle history, and shift summaries.
- Added God Mode, disabled by default, to preserve active trips across vehicle reset.
- Added Debug logging, enabled by default.
- Added structured `[TaxiDriver]` operation, runtime, LAN, vehicle-lifecycle, warning, and error records.
- Warnings and errors remain logged when verbose debug records are disabled.

### Architecture, packaging, and tests

- Added focused `hudPublisher.lua`, `vehicleScanGuard.lua`, and `logger.lua` modules.
- Moved Vehicle Lua files from `extensions/auto` to lazy `extensions` loading.
- Packaging now requires all new modules, rejects automatic TaxiDriver vehicle extensions, and verifies 40 archive entries.
- Passed 258 responsive UI states, eight localizations, scaling, compact layouts, and DPR 2 HiDPI rendering.
- Added 48 Connected Phone performance/God Mode/debug combinations.
- Added revision-gap, settings-race, hidden-CEF, frame-budget, lazy-extension, and 500-respawn regression coverage.
- Added a physical range-input test proving that selecting 73% transmits `cheatSetEnergyPercent(73)`.
- Existing 2.25.1 settings and progression documents remain compatible.

## 2.25.1 — Stability & UI Polish

See the [2.25.1 GitHub release](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v2.25.1) for the complete native UI, minimap, mobile-audio, and long-route stability notes.

## 2.25.0 — Gameplay Overhaul

### Gameplay

- Added a complete shift lifecycle with rides, gross income, fuel costs, penalty losses, net income, average rating, and a previous-shift summary.
- Renamed the primary action to **Start Shift** in all eight localizations.
- Added optional **Random Events** behind a separate persistent toggle: cancellation before pickup, destination changes, additional stops, conditional tips, and fragile cargo.

### Orders and active trips

- Added order sorting by highest fare, nearest pickup, shortest duration, and income per kilometre/mile.
- Replaced the native HTML order selector with a CEF-safe button menu so sorting works at every interface scale.
- Added estimated income per minute and per kilometre/mile to order cards.
- Added projected final payout, fuel sufficiency, next-stop information, and a collapsible violation summary to active trips.

### Vehicles and profile

- Added a persistent per-configuration odometer in `vehicles.json`.
- Added the current vehicle's BeamNG preview, selector name, odometer, fuel/charge, and range to the start screen.
- Made the vehicle card open BeamNG's native vehicle selector.
- Made vehicle identity and mileage refresh immediately after switching vehicles or reloading a level.
- Expanded the Vehicles journal with mileage, ride and income totals, averages, ratings, passenger/cargo split, losses, fuel use/cost, and profit per distance.
- Added journal sorting and stopped retaining vehicles with zero completed work.

### Refueling

- Added a distinct **Magic Fuel** fallback for maps without a compatible station.
- Added quick-fill presets, before/after level, unit price, total cost, projected range, and active-order sufficiency.

### Architecture and fixes

- Split the main GE extension into focused persistence, routing, vehicle-control, vehicle-history, shift-tracking, and trip-event modules.
- Fixed Fatal Lua errors from unavailable `getRoadLink` and incorrect player-vehicle API usage.
- Fixed stale selected-vehicle data and start-shift crashes.
- Added a deterministic packaging script with archive-entry and installed-hash verification.

### Testing

- Expanded responsive visual and interaction coverage to 258 states across both interfaces, all eight locales, scaling, and HiDPI.
- Added a 20-state UI settings/scenario matrix and Lua combinatorics for four settings combinations across four order types.
- Added syntax checks for all 16 Lua files and regression coverage for sorting, vehicle selection/history, route lookup, refueling projections, and collapsed violations.

See also the [2.25.0 GitHub release](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/tag/v2.25.0).

## 2.24.0 — Interface scaling, Connected Phone map, and iOS audio

### Added

- Added full-interface scaling from 80% to 180% in 10% steps for both the in-game UI App and Connected Phone Web UI.
- Added automatic migration from the former `fontBoost` setting to the equivalent new `uiScalePercent` value.
- Added a Web Audio playback engine for Connected Phone, with decoded embedded sounds, overlapping event playback, and an HTML Audio fallback.
- Added short-lived audio event queuing so game events received before Safari unlocks audio can still play after the first interaction.

### Improved

- Replaced text-only enlargement with layout-level scaling of typography, controls, icons, maps, spacing, and touch targets.
- Added high-scale layout adaptations that preserve the AppBar, keep trip content scrollable, keep the active-trip footer reachable, and wrap important values instead of truncating them.
- Made Connected Phone navigation start closer to the vehicle and zoom out more gradually at speed, with smooth camera interpolation and a smaller mobile vehicle pointer.
- Added automatic Connected Phone audio resume attempts after pointer, touch, keyboard, and Safari foreground events.
- Updated all eight localizations for the new interface-scale control and explanatory text.

### Fixed

- Fixed Connected Phone sounds that passed the manual test but were silently lost when game events fired on iPhone outside a user gesture.
- Fixed inconsistent scaling where headings and labels changed size while surrounding controls and geometry remained unchanged.
- Fixed high-scale content collisions, clipped trip information, and unreachable footer controls in compact layouts.
- Fixed overly aggressive Connected Phone map zoom that made the vehicle pointer dominate the useful road area at ordinary driving speeds.

### Testing

- Expanded automated responsive coverage from 211 to 230 states across both interface modes.
- Added coverage for every scale step from 80% through 180%, legacy-setting migration, scaled geometry, map bounds, and HiDPI canvas rendering.
- Added Connected Phone map-radius checks at 0, 60, and 120 km/h.
- Added an iOS-style AudioContext gate test covering queued offline events, first-interaction unlock, normal online playback, and rapid overlapping event bursts.

## 2.23.0 — Responsive UI overhaul

- Introduced a consistent Noto Sans type system for captions, body text, labels, headings, titles, and display values across every font-size preset.
- Standardized spacing, radii, borders, colors, control sizes, and text contrast throughout the in-game phone and Connected Phone surfaces.
- Reworked the trip layout so the map and content share available space predictably, while the active-trip footer remains sticky and reachable.
- Removed avoidable ellipsis truncation from important trip, delivery, review, and settings content; values now wrap within collision-safe cards.
- Added dedicated Connected Phone styles for narrow phones, tablets, desktop browsers, landscape screens, safe-area insets, wide order grids, profile panels, and settings navigation.
- Preserved the app bar across Web UI states and improved compact-mode density at small and landscape resolutions.
- Added a large circular remaining-fuel gauge during fuel-station detours, including two-decimal quantity, percentage, and estimated range.
- Added maximum-capacity and percentage fields to vehicle-energy telemetry, including aggregation across compatible storage tanks.
- Fixed Connected Phone startup failing at **Live trip state** by subscribing the lightweight WebSocket client to BeamNG GUI hooks before requesting `TaxiDriverHUDState`.
- Improved the staged external loader on short landscape screens and kept all recovery controls reachable without horizontal overflow.
- Expanded automated coverage to 211 responsive states across the in-game UI and Web UI, all eight locales, three font scales, portrait/landscape layouts, and DPR 2 HiDPI rendering.
- Added 11 visual regression baselines, collision/overflow audits, native-resolution canvas assertions, and a regression check for the external GUI-hook subscription.

## 2.22.2

- Fixed the Cheat Zone rating setter so the chosen value is persisted and immediately republished to both HUD and profile views.
- Removed callback-incompatible `if`/`return` control flow from the UI-to-Lua rating command, resolving the Fatal Lua Error introduced by the short-lived 2.22.1 build.
- Added independent switches for all seven TaxiDriver sound groups: clicks, new rides, online, offline, penalties, passenger messages, and overspeed warnings.
- Updated the Audio Test button to select only from currently enabled sound groups.
- Added regression coverage for the serialized rating command and muted overspeed-warning behavior.
- Synchronized all eight localization dictionaries at 324 keys each.

## 2.22.1

- Added the first implementation of per-sound audio switches.
- Added stricter validation and logging around Cheat Zone rating input.
- Attempted to return the authoritative rating through a callback; its generated conditional Lua command could fail and was replaced in 2.22.2.

## 2.22.0

- Added a configurable overspeed warning margin from 0–30 km/h, defaulting to 10 km/h.
- The trip speed-limit sign now turns red for the complete duration of an active warning.
- Added a one-shot overspeed alert that rearms only after speed returns below the trigger.
- Integrated the new sound with BeamNG Interface Volume, TaxiDriver app volume, Silent Mode, sound testing, and the external phone cache.
- Fixed Cheat Zone rating changes not refreshing the visible HUD/profile rating after pressing **Set**.
- Added interaction tests for rating updates and overspeed warning entry/release behavior.

## 2.21.0–2.21.8 — Experimental Connected Phone hardening

- Added a detailed staged loader for game connection, runtime, interface/sounds, and live state.
- Added stable token identity, private IPv4 selection, QR pairing, and session-only startup behavior.
- Connected phone is always disabled when the UI App starts and must be enabled explicitly.
- Added live state reconstruction so refreshing the browser no longer resets the shift or current order.
- Added external sound caching and the same application/game-volume behavior as the in-game phone.
- Added a lightweight in-game phone button while an external device is connected.
- Removed Minimize from the external Web UI.
- Added a heading-following external canvas map with active route, complete chunked road graph, terrain tiles when available, vehicle position, and dynamic zoom.
- Added an in-mod LuaSocket bridge from the computer's private IPv4 address to BeamNG's loopback-only native External UI server. No companion executable is required in production.
- Added a real-subnet automated test that verifies HTTP, WebSocket Upgrade, and bidirectional data through the bridge.
- Added 41 mock-driven visual/interaction states covering full, compact, settings, connection, trip, cargo, fuel, loader, external map, overspeed, and other screens.
- Added best-effort trunk/tailgate operation during cargo loading and unloading.

> **Experimental networking requirement:** Connected phone requires TCP port **8085** to be free and BeamNG.drive to have inbound private-network permission in the operating-system firewall/security suite. If the port is occupied or the game is denied network access, the external Web UI will not open from another device.

## 2.20.0 — Connected Phone foundation

- Added experimental local-network sharing for the TaxiDriver phone through BeamNG External UI.
- Added synchronized in-game/external state and interactive browser controls.
- Added QR/link presentation, connection status, and trusted-network security guidance.
- Added an external-only phone runtime instead of launching BeamNG's complete UI in the browser.

## 2.19.0 — Settings and customization overhaul

- Rebuilt Settings as expandable General, Gameplay, Navigation, Audio, Connected phone, and Cheat Zone categories.
- Settings now apply automatically without a Save Settings button.
- Added Italian, bringing the interface to eight complete localizations.
- Added metric/imperial units and 12/24-hour clock formats.
- Added fully adjustable Custom difficulty sliders and individual penalty switches.
- Added a portable `difficulty.json` for sharing Custom difficulty configurations.
- Added dynamic map-zoom intensity and passenger/delivery order-ratio settings.
- Added TaxiDriver volume control with a random Test sound button.
- Added Cheat Zone rating, review, wallet, economy multiplier, and progress-reset tools.

## 2.18.0 — Cargo deliveries and compact dashboard

- Added long-distance cargo deliveries with 2–250 kg physical vehicle mass.
- Added weight-based payout premiums up to +150% at 250 kg.
- Added collision-only package damage, proportional payout reduction, and delivery ratings.
- Improved dispatcher fallback and spatial route diversity on sparse maps.
- Added a separate compact navigation dashboard with map and essential statistics.
- Added fuel/charge quantity and estimated range to the ride footer.
- Added TaxiDriver sound-volume control and sound testing.
