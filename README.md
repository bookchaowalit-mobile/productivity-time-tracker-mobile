# Time Tracker — Mobile

.NET MAUI app for **Time Tracker** — track time per project and turn it into billable hours.

Part of [Chaowalit Greepoke](https://bookchaowalit.com)'s 101 Portfolio Projects.

## Canonical .NET MAUI template

This repo **is the canonical .NET MAUI 11 template** of `bookchaowalit-mobile`.
These repos are name-substituted copies of its layout, build setup and CI
(consolidation or archiving pending owner decision D5 / BD-033):

- [`commerce-ticket-booking-mobile`](https://github.com/bookchaowalit-mobile/commerce-ticket-booking-mobile)
- [`ai-text-summarizer-mobile`](https://github.com/bookchaowalit-mobile/ai-text-summarizer-mobile)

What the product does today: [PRODUCT.md](PRODUCT.md).

## Status

- `src/TimeTracker.Core` — plain `net11.0` class library with the app's domain
  logic, covered by xUnit tests in `tests/TimeTracker.Core.Tests` (36 tests, 3 files).
- `TimeTracker.csproj` + XAML at the repo root — the .NET MAUI 11 app in the standard
  `dotnet new maui` layout (`App.xaml`, `AppShell.xaml`, `MauiProgram.cs`,
  `Platforms/Android`, `Platforms/iOS`, `Resources/`). Two tabs: **Timer** (start/switch/stop, live elapsed time, entry list) and **Reports** (totals per project with billable amount at an hourly rate, 15-minute increments).
  State is in memory for now (see [docs/UPGRADE-PLAN.md](docs/UPGRADE-PLAN.md)).
- Verified locally without the MAUI workload: the shared XAML/C# compiles
  against `Microsoft.Maui.Controls` 11 with XamlC (`-p:MauiSharedCheck=true`,
  which builds a plain `net11.0` target and skips `Platforms/`). The Android and iOS heads have separate CI jobs.

## Core features (`TimeTracker.Core`)

- Single running timer; starting another project stops the current one; zero-length sessions are discarded
- Manual entries with overlap detection
- Totals per project (case-insensitive) and per local day, splitting sessions that cross midnight
- Round-up to billing increments and billable amount (`decimal`, away-from-zero rounding)
- Duration formatting (`1h 05m`)

## Tech Stack

- **Core:** C# / .NET 11 class library (nullable enabled, warnings as errors)
- **Tests:** xUnit
- **App:** .NET MAUI 11 — Android, iOS

## Getting Started

```bash
dotnet test tests/TimeTracker.Core.Tests                                    # core + unit tests
dotnet build TimeTracker.csproj -c Release -p:MauiSharedCheck=true          # app XAML/C# check, no workload needed
dotnet workload install maui-android --version 11.0.101.1 && dotnet build TimeTracker.csproj -f net11.0-android   # Android app (needs Android SDK + JDK 21)
dotnet workload install maui-ios --version 11.0.101.1 && dotnet build TimeTracker.csproj -p:MauiIosSimulatorCheck=true
```

On Linux, the app uses the Android target. The iOS simulator build requires
macOS with Xcode 27.2 selected and the iOS 27.2 simulator runtime.

`global.json` pins SDK `11.0.100`; the install commands pin workload set `11.0.101.1`
(in `global.json` it would be required by the builds that use no workload). Android builds
require JDK 21 and the Android 37 SDK. The app supports Android 7.0 (API 24) and
iOS 15 or later.

## CI

`.github/workflows/build.yml` uses GitHub-hosted Ubuntu and the Xcode 27 image:

1. `core` — `dotnet test tests/TimeTracker.Core.Tests -c Release`
2. `app-shared` — `dotnet build TimeTracker.csproj -c Release -p:MauiSharedCheck=true` (XamlC, no workload)
3. `android` — `dotnet workload install maui-android --version 11.0.101.1` + `dotnet build -f net11.0-android`
4. `ios` — build and launch on an iOS 27.2 simulator
5. `security` — shared Gitleaks, Semgrep, OSV-Scanner and Trivy checks

## Related

- **Frontend:** [bookchaowalit-website/time-tracker-frontend](https://github.com/bookchaowalit-website/bookchaowalit-time-tracker-frontend)
- **Portfolio:** [bookchaowalit.com](https://bookchaowalit.com)

## License

MIT
