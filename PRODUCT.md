# Time Tracker (mobile) — product notes

Describes only what exists in this repository as of 2026-12-02.

## What it is

A .NET MAUI 11 app that times work per project and turns the time into
billable amounts. It is also the **canonical .NET MAUI template** of the
`bookchaowalit-mobile` portfolio; `commerce-ticket-booking-mobile` and
`ai-text-summarizer-mobile` are copies of its layout and CI.

## Screens (2 tabs, `AppShell`)

- **Timer** (`MainPage`): project name field, Start / Stop buttons, status,
  live elapsed time, list of finished entries. Starting a different project
  stops the running one; zero-length sessions are dropped.
- **Reports** (`ReportsPage`): totals per project and the billable amount at
  an hourly rate typed by the user (locale-aware number parsing), billed in
  15-minute increments rounded up.

## Data

- All state is in memory (`TrackerState`), for the app session only. There is
  no persistence, no account, no backend, no network use (the Android manifest
  does not request INTERNET) and no analytics.

## Domain logic (`src/TimeTracker.Core`, plain `net11.0`)

Single running timer, manual entries with overlap detection, totals per
project (case-insensitive) and per local day (sessions crossing midnight are
split), round-up to billing increments, `decimal` billable amounts, duration
formatting. Covered by 36 xUnit tests in `tests/TimeTracker.Core.Tests`
(3 files: `TimeTrackingTests.cs`, `EdgeCaseTests.cs`, `Pass3Tests.cs`).

## Build and distribution status

- CI runs core tests, compiles shared XAML, builds an Android Debug package,
  and checks build and launch on iOS 27.2 Simulator. SDK and workload versions
  are pinned by `global.json`.
- Release acceptance requires device testing, a signed build and owner review
  of the Android API 24 and iOS 15 minimums.

## Not built yet

Persistence (SQLite), manual-entry form, weekly report and CSV export. See [docs/UPGRADE-PLAN.md](docs/UPGRADE-PLAN.md).
