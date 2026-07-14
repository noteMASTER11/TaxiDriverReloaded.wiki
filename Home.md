# TaxiDriver Reloaded Wiki

TaxiDriver Reloaded is a universal taxi gameplay mode for BeamNG.drive Free Roam. It runs as the `TaxiDriverHUD` UI App and combines dynamic road-graph orders, passenger behavior, navigation, fares, persistent progression, and optional paid refueling.

> Documentation version: **2.14.1**<br>
> Target game version: **BeamNG.drive 0.38.6**

## Start here

- **Players:** [[Installation and Quick Start]] → [[Gameplay and Ride Lifecycle]]
- **Realistic economy:** [[Realistic Refueling]]
- **Settings and saved progress:** [[Settings, Localization and Audio]] and [[Driver Profile and Persistence]]
- **Mod developers:** [[Architecture]] → [[Configuration Reference]] → [[Lua API and UI Events]] → [[HUD State Reference]] → [[Developer Guide]]
- **Problems and compatibility:** [[Troubleshooting and Compatibility]]

## Core capabilities

| Area | Implementation |
| --- | --- |
| Runtime model | Free Roam GE extension, not a scenario |
| Dispatcher | 10–12 gradually generated regular, rush, and multi-stop requests |
| Route points | Semantic map objects plus road-edge fallbacks; no per-map coordinate list |
| Navigation | Native rectangular minimap, ground route, ETA, speed limit, and dynamic zoom |
| Passenger model | Random identity, emoji chat, dynamic mood, penalty tolerance, stress, and early exit |
| Economy | Distance/time fare, rating bonus, capped penalties, persistent wallet |
| Realistic mode | Paid fuel/energy, station routing, in-phone overlay, timed refueling |
| Persistence | Separate settings, profile, and progress JSON documents |
| UI | AngularJS BeamNG UI App with seven localizations and six sound groups |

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
8. [[Architecture]]
9. [[Configuration Reference]]
10. [[Lua API and UI Events]]
11. [[HUD State Reference]]
12. [[Developer Guide]]
13. [[Troubleshooting and Compatibility]]
