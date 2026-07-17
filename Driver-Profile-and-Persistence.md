# Driver Profile and Persistence

TaxiDriver stores user data outside the mod archive under:

```text
%LOCALAPPDATA%\BeamNG\BeamNG.drive\current\settings\TaxiDriver\
```

General settings, portable difficulty, profile, progress, per-vehicle history, and LAN pairing identity are separate so one corrupt document does not reset unrelated data.

## `settings.json`

```json
{
  "schemaVersion": 1,
  "modVersion": "3.0.0-beta",
  "language": "en",
  "rememberLanguage": false,
  "difficulty": "standard",
  "uiScalePercent": 100,
  "appVolume": 0.65,
  "unitSystem": "metric",
  "timeFormat": "12h",
  "dynamicZoomIntensity": 100,
  "economyMultiplier": 1,
  "deliveryOrderSharePercent": 50,
  "silentMode": false,
  "showRouteGuidance": true,
  "realisticMode": false,
  "randomEventsEnabled": false
}
```

`uiScalePercent` is rounded to 10% steps and clamped to 80–180%. Version 2.24.0 migrates a legacy `fontBoost` value automatically; the previous default `2` maps to 100%. `appVolume` is clamped to 0–1. Unsupported languages and difficulties return to defaults. Connected phone is deliberately excluded and always starts disabled.

## `difficulty.json`

This portable file contains the Custom difficulty slider values and the seven individual penalty switches. It can be shared between players without exposing profile, wallet, language, or LAN pairing data. Invalid fields are clamped to the ranges defined in `config.lua`.

## `profile.json`

```json
{
  "schemaVersion": 1,
  "modVersion": "3.0.0-beta",
  "fullName": "John Doe",
  "birthDate": "",
  "avatar": "🙂"
}
```

- Names are trimmed, internal repeated spaces are collapsed, and length is limited to 160 bytes.
- Birth date uses `YYYY-MM-DD`, must represent a valid calendar date, and accepts years from 1900 through the current year.
- Avatar must be one of the 32 values defined in `identity.lua`.

Age is calculated by the UI and is not persisted.

## `progress.json`

The progress document contains:

- wallet balance;
- current rating;
- accumulated rating total and count;
- completed ride count;
- monotonically increasing sequence ID;
- passenger reviews;
- rating history;
- balance history.

Representative structure:

```json
{
  "schemaVersion": 1,
  "modVersion": "3.0.0-beta",
  "balance": 24.75,
  "rating": 4.82,
  "ratingTotal": 48.2,
  "ratingCount": 10,
  "completedRides": 10,
  "sequence": 10,
  "reviews": [
    {
      "id": 10,
      "passengerName": "Amelia Howard",
      "emoji": "😍",
      "quality": 94,
      "fare": 12.85,
      "rating": 4.82,
      "timestamp": 1784040000,
      "outcome": "completed"
    }
  ],
  "ratingHistory": [{"index": 10, "value": 4.82, "timestamp": 1784040000}],
  "balanceHistory": [{"index": 10, "value": 24.75, "timestamp": 1784040000}]
}
```

`progress.json` also stores `lastShift`, including timestamps, ride count, gross income, fuel cost, penalty loss, net income, rating total, and average rating.

Valid outcomes include passenger completion/exit/abandonment and delivery completion/abandonment.

Reviews and history are not given a fixed retention limit. The UI paginates reviews in groups of six.

## `vehicles.json`

The vehicle journal is keyed by BeamNG model and configuration identity. A record is persisted only after that vehicle completes at least one ride. Each record can contain:

- selector name and preview path;
- total odometer distance tracked by TaxiDriver;
- completed, passenger, and cargo ride counts;
- total and average income;
- rating total/count and average rating;
- penalty and cargo-damage losses;
- consumed fuel/energy and fuel cost;
- work-route distance and profit per kilometre.

The currently selected vehicle is available to the start screen even before it qualifies for history. Vehicle switching and level reloads refresh the card immediately. Implausible reset/teleport jumps are rejected from odometer accumulation.

## Validation and recovery

Every file has `schemaVersion = 1`. On extension load:

1. the file is read inside `pcall`;
2. schema and fields are sanitized;
3. unsupported schema or invalid root data falls back to defaults;
4. a canonical sanitized document is immediately written back.

If `progress.json` does not exist, the extension can import balance/rating values from BeamNG extension serialization once, then writes the new progress file.

## Write points

- Settings and portable difficulty: automatically after a UI change debounce.
- Profile: when the profile identity page is saved.
- Progress: completed ride, passenger exit, driver abandonment, shift completion, fuel purchase, mission end, and extension unload.
- Vehicle history: travelled distance debounce, completed ride, mission end, and extension unload.

## Backup and reset

To back up progress, copy the complete `settings/TaxiDriver` directory while the game is not writing it.

To reset only one category, remove the corresponding JSON file. The next extension load recreates that file with defaults and leaves the other documents untouched.

## `lan.json`

`lan.json` stores the stable random External Web UI token and last selected private IPv4 address. It does **not** store an enabled flag. Connected phone remains off after every mod/UI App start. Delete this file to generate a new pairing token.
