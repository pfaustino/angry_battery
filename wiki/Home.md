# Angry Battery — Architecture (full scope)

Android battery monitor utility with personality — Vampire Hunter idle-drain detection. **v1.0.2+3**. Flutter + Kotlin native bridges.

## Stack

| Layer | Technology |
|-------|------------|
| UI | Flutter / Dart 3.10+, Material dark, Provider |
| Android native | Kotlin `MethodChannel` + `EventChannel` |
| Charts | `fl_chart` |
| Storage | `shared_preferences` |
| Notifications | `flutter_local_notifications` |

**Primary platform:** Android. iOS/Windows folders are Flutter scaffold without native feature parity.

## App architecture

```
lib/main.dart (AngryBatteryApp)
  └── MultiProvider
        ├── BatteryService
        ├── VampireService
        └── MaterialApp → HomeScreen

Screens              Services                 Widgets
────────             ────────                 ───────
home_screen          battery_service          battery_indicator
settings_screen      vampire_service          stat_card
app_usage_screen     app_usage_service        usage_chart
trusted_apps         notification_service     vampire_hunter_card
vampire_hunter_detail
```

## Android native (`android/...`)

| Component | Role |
|-----------|------|
| `MainActivity.kt` | Platform channels: usage stats, battery diagnostics, screen events |
| `BatteryBroadcastReceiver.kt` | Battery change intents |
| `BatteryNotificationService.kt` | Foreground service on battery events |

Permissions: `PACKAGE_USAGE_STATS`, `POST_NOTIFICATIONS`, `BATTERY_STATS`.

## Vampire Hunter

`VampireService` tracks screen-off drain, flags suspect apps, trusted-app whitelist, persisted alerts.

## BatteryService

Live level/state polling, history for charts, time-to-full/empty estimates, native stats (temperature, health, cycles, screen-on time).

## Deployment

Release signing (`key.properties`). Play Store copy in `marketing/play_store_description.md`. Privacy/compliance docs in `marketing/`.

## Tests

`test/widget_test.dart` — smoke widget test. No CI workflow in repo yet.

## Docs

`marketing/` (Play Store, privacy). ADRs: `docs/adr/`.
