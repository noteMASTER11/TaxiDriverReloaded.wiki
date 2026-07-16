# TaxiDriver Reloaded Wiki

TaxiDriver Reloaded is a universal taxi gameplay mode for BeamNG.drive Free Roam. It runs as the `TaxiDriverHUD` UI App and combines dynamic road-graph orders, passenger behavior, navigation, fares, persistent progression, and optional paid refueling.

> Documentation version: **2.25.0 — Gameplay Overhaul**<br>
> Target game version: **BeamNG.drive 0.38.6**

## Start here

- **Players:** [[Installation and Quick Start]] → [[Gameplay and Ride Lifecycle]]
- **Realistic economy:** [[Realistic Refueling]]
- **Cargo work:** [[Cargo Deliveries]]
- **Settings and saved progress:** [[Settings, Localization and Audio]] and [[Driver Profile and Persistence]]
- **Experimental connected phone:** [[External Web UI]]
- **Mod developers:** [[Architecture]] → [[Configuration Reference]] → [[Lua API and UI Events]] → [[HUD State Reference]] → [[Developer Guide]]
- **Problems and compatibility:** [[Troubleshooting and Compatibility]]
- **Release history:** [[Changelog]]

## Core capabilities

| Area | Implementation |
| --- | --- |
| Runtime model | Free Roam GE extension, not a scenario |
| Dispatcher | 10–12 gradually generated regular, rush, multi-stop, and cargo requests with sorting and income-efficiency estimates |
| Route points | Semantic map objects plus road-edge fallbacks; no per-map coordinate list |
| Navigation | Native rectangular minimap, ground route, ETA, speed limit, and dynamic zoom |
| Passenger model | Random identity, emoji chat, dynamic mood, penalty tolerance, stress, early exit, and optional trip events |
| Cargo model | 2–250 kg physical cargo mass, collision damage, weight premium, delivery rating, and optional fragile-cargo events |
| Economy | Distance/time fare, rating bonus, cargo weight premium, capped penalties, persistent wallet |
| Realistic mode | Paid fuel/energy, station routing, Magic Fuel fallback, quick-fill presets, projections, and timed refueling |
| Persistence | Separate general settings, shareable difficulty, profile, progress, per-vehicle history, and LAN identity JSON documents |
| UI | Responsive AngularJS BeamNG UI App with a consistent type scale, 80–180% full-interface scaling, eight localizations, sticky trip controls, seven sound groups, and a separate minimized dashboard |
| Connected phone | Experimental responsive Web UI with QR pairing, synchronized live state, phone-specific map zoom, iOS-safe event audio, full road-map export, and an in-mod LAN bridge |

## Repository and releases

- [Source repository](https://github.com/noteMASTER11/TaxiDriverReloaded)
- [Latest release](https://github.com/noteMASTER11/TaxiDriverReloaded/releases/latest)
- [Original TaxiDriver by Incognito](https://www.beamng.com/resources/taxidriver.28763/)

TaxiDriver Reloaded is an independent reimagining. It is not an official update to the original resource.

## Documentation map

1. [[Installation and Quick Start]]
2. [[Gameplay and Ride Lifecycle]]
3. [[Order Generation and Routing]]
4. [[Passengers, Fares and Ratings]]
5. [[Realistic Refueling]]
6. [[Driver Profile and Persistence]]
7. [[Settings, Localization and Audio]]
8. [[External Web UI]]
9. [[Architecture]]
10. [[Configuration Reference]]
11. [[Lua API and UI Events]]
12. [[HUD State Reference]]
13. [[Developer Guide]]
14. [[Troubleshooting and Compatibility]]
