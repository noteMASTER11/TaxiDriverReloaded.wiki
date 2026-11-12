# BeamNG.Earth Integration

Available in TaxiDriver **5.0.2**, targeting **BeamNG.drive 0.40.5**. Earth support was verified with **BeamNG.Earth 1.9.1-beta** and remains experimental.

## Requirements and activation

1. Install [BeamNG.Earth](https://github.com/tecnagamer/beamng.earth) separately and start its companion server.
2. Load the **BeamNG.Earth** level in Free Roam and wait for the world around the vehicle to finish loading.
3. Add one **TaxiDriverHUD** UI App to the layout. The blue **Earth routes** button appears on the home screen.

TaxiDriver detects the active Earth world, rather than just the presence of an installed Earth mod. On an ordinary map, Earth controls are hidden and the normal local dispatcher is used. An installed Earth API can remain loaded after leaving its level; this does not enable Earth mode on the ordinary map.

Inside Earth, loading or a disconnected companion is reported as a status. Starting a trip and vehicle-origin actions require a ready world and a vehicle position, rather than the free camera.

## Choose and preview a route

| Mode | Start point | Destination |
| --- | --- | --- |
| Current vehicle → B | The vehicle's geographic position when the preview is requested | Selected point B |
| A → B | Selected point A | Selected point B |

1. Open **Earth routes** and choose the mode.
2. Enter a city, settlement, street or full address. Press **Search**, then select a returned result for each required point.
3. Press **Preview route**. The distance and travel time come from Earth's world road-routing service, not the currently loaded local BeamNG graph.
4. Choose whether to travel **Without a passenger**, then press the blue **Start trip** button.

Selecting a result or previewing a route does not move the vehicle. In A → B mode, **Teleport to A** is a separate explicit action; it snaps the chosen point to a road before asking Earth to teleport.

**Navigate to A/B** sends that selected point to Earth GPS. It is a direct navigation action, separate from starting a TaxiDriver trip. Navigation and teleport actions cannot take over an active paid taxi shift.

## Address search and labels

TaxiDriver passes the complete search text to Earth's existing geocoder. English place names and full addresses such as `10 Downing Street, London` can be used when the provider recognises them. Available names and address detail depend on that provider and its underlying data.

Order cards display the house number, street and settlement when supplied. Address enrichment happens after the offer is published, in a bounded background queue. If Earth supplies only a settlement, that is what the card shows; TaxiDriver does not invent a house number.

Native text fields use BeamNG's typing mode, so typing an address does not activate driving bindings.

## Paid taxi trips

Leave **Without a passenger** unchecked to create a paid passenger order from the preview. The ordinary acceptance, pickup, boarding, fare and completion flow applies. The preview uses road-snapped endpoints for the trip.

This is independent of the normal home **Start Shift** flow. On Earth, that ordinary dispatcher also automatically uses world routing for its passenger/cargo offers instead of limiting destinations to the small local streamed road graph.

## Personal trips without a passenger

Select **Without a passenger** before starting either route mode. The checkbox is saved immediately with Earth preferences.

- No taxi shift, passenger, cargo, fare or trip penalty is created by personal navigation. The route itself does not change the wallet or rating.
- In A → B mode, GPS leads to A first if the vehicle is away from it, then continues to B. It does not teleport automatically.
- Geographic proximity and low vehicle speed are required to advance or finish. Progress waits while Earth is loading.
- The personal-route screen and compact HUD show destination, remaining distance, ETA and progress. **End route** stops personal navigation.
- A manually selected replacement GPS destination is preserved when TaxiDriver retires its own route.

Selected points, history, the random-distance limit and the checkbox are persisted. The active personal navigation session is runtime state; it is not a paid shift-history entry or a promise of automatic trip resumption after restarting the game.

## Fuel and repair during personal travel

Use **Refuel** in the phone header or the **fuel icon** in the compact HUD. The compact shortcut opens the full phone's combined fuel/repair form.

- On Earth maps without compatible native stations, the existing **Magic Fuel** service operates at the current vehicle.
- Opening or closing this form does not start a taxi shift or replace the personal GPS destination.
- Stop the vehicle to fill or repair. Refueling and repair cannot run simultaneously; a vehicle below the repair threshold does not need a repair purchase.
- With **Realistic Mode enabled**, normal service prices apply and affordability is checked again at completion. With it disabled, personal fuel and repair service is free.
- Purchased energy is persisted; cancelled/stale callbacks cannot deliver or charge after the service context is closed or the vehicle is replaced.

See [[Realistic Refueling]] for units, prices and service timing.

## Random routes and long distances

The saved Earth random-distance setting is **1–600 km**, measured against the returned road distance. The ordinary Earth dispatcher uses this configured maximum when **Unlimited route length** is enabled; otherwise its usual 25 km maximum applies.

The **600 km cap applies to random routes**. Explicitly selected A → B routes have no 600 km cap. A routing provider may still reject a disconnected or unavailable route, or a request may time out.

TaxiDriver prioritises cached city/town candidates and mixes short, medium and long destinations. It sends one asynchronous world-route request at a time and bounds candidates, retries and caches. It does not load a continent-sized road graph into BeamNG or start downloading the whole route corridor; Earth's normal streaming continues around the vehicle.

## Map and compact street label

TaxiDriver uses its own renderer, texture and incremental index for Earth's current streamed roads. The stock Navigation widget retains its own renderer, camera and controls. New/rebased Earth graphs update the private map instead of leaving the old clipped road cache in place.

The compact map remains available with taxi mode off. Its bottom-centre location line reads the current street from Earth's existing location API once per second, falls back to the settlement when appropriate, and disappears outside Earth. It does not make extra geocoding requests.

The visible native map shows the streamed area. The whole-trip remaining distance and ETA come from Earth GPS; a long trip does not require drawing its complete geometry inside the HUD.

## Scope

Earth AI Driver, fleet world jobs, multi-stop/route-changing events and follow-up orders are not enabled by this integration. AI Driver, Connected Phone and Earth support retain their experimental status. Existing ordinary-map behavior remains documented in [[Gameplay and Ride Lifecycle]] and [[Navigation and Map Controls]].

For missing controls, unavailable routes or incomplete maps, see [[Troubleshooting and Compatibility]]. Technical details are in [[Architecture]], [[Lua API and UI Events]] and [[Runtime Reliability and Performance]].
