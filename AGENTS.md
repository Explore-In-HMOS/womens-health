# Women's Health

Smart wearable (HarmonyOS watch) cycle tracker. First launch shows a setup page (a `DatePicker` for the last period start, saved with a 28-day default cycle); after that the app opens on a dashboard with a two-layer ring `Progress` gauge showing the current cycle day and the days remaining, colored for period or follicular phase. "Process To Calendar" writes a recurring "Menstrual Period" event (12 occurrences, every `cycleLength` days, reminder one day before) into a local calendar through Calendar Kit. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder (`Setup`, `Dashboard`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Calendar Kit (`calendarManager`), Ability Kit (`abilityAccessCtrl`, `wantAgent`), Background Tasks Kit (`reminderAgentManager`), Notification Kit (`notificationManager`), ArkUI `PersistentStorage` |
| Permissions | `ohos.permission.READ_CALENDAR`, `ohos.permission.WRITE_CALENDAR` (requested at runtime in `EntryAbility.onWindowStageCreate`), `ohos.permission.PUBLISH_AGENT_REMINDER` |

## Layout

All paths under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `entryability/EntryAbility.ets` | Requests calendar permissions, then sets `GlobalContext.calendarMgr` |
| `pages/Index.ets` | `PersistentStorage` props `lastPeriodDate`, `cycleLength`; pushes `Setup` or `Dashboard` |
| `pages/SetupPage.ets` | Date picker, "Save and Start" stores the values in `AppStorage` and replaces the route with `Dashboard` |
| `pages/DashboardPage.ets` | Cycle day math, ring gauge, calendar sync button |
| `services/CalendarService.ets` | Creates or reuses a local calendar account and adds the recurring event |
| `services/NotificationService.ets` | `scheduleCycleReminder` (calendar reminder via `reminderAgentManager`) and `sendDailyLogRequest` (notification with "feel good"/"pain" action buttons); not called from any page |

## Data model

- `lastPeriodDate` (ms timestamp, 0 = not set) and `cycleLength` (days) persist through `PersistentStorage`; `periodDuration` is a `@StorageLink` with default 5 and is not persisted.
- Day of cycle: `ceil(|today - lastPeriod| / 1 day) % cycleLength`, with 0 shown as day 1.
- Calendar writes need `GlobalContext.calendarMgr`; it stays `null` if the user denies the calendar permissions.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later and let it sync.
2. Signing: `build-profile.json5` has no `signingConfigs` entry while the product uses `signingConfig: "default"`. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID; do not commit the result.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch (calendar and reminders need a real device): [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Wire `NotificationService` into the UI before documenting reminders or symptom logging as features; publishing notifications also needs notification permission from the user (`requestEnableNotification`).
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
