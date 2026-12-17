# Working on Tom's Daybook

Read SPEC.md before starting a milestone. Build in the milestone order in SPEC.md section 10, and keep each milestone shippable.

## Rules

- **Local-only.** No network calls, no third-party SDKs, no analytics. Ask before adding any dependency.
- **Money is `Decimal`,** never `Double`. Format with the user's locale currency style.
- **Payments belong to the cycle the bill is due,** not the date paid.
- **Yearly bills are never divided into monthly amounts.** Show the full price on the renewal date.
- All data access goes through the `Store` layer. Views don't touch SwiftData queries for writes directly.
- iOS is the primary target. Keep shared code platform-neutral; put platform UI in per-platform folders.
- No real financial data in the repo: no starter-data JSON, screenshots with real balances, or test fixtures with real amounts. Use made-up sample data for previews and tests.

- **Credit card balances are $0 in v1.** Purchases are tagged with the card but never build a balance.
- **Colors and icon:** use the named colors in `Design/Assets.xcassets` and the rules in SPEC.md 4.7. Move that catalog into the app target as its asset catalog.
- Distribution is TestFlight and local installs only. No App Store release planned.

## Build and test

- Run builds and tests with `xcodebuild` against an iPhone simulator, for example:
  `xcodebuild -scheme TomsDaybook -destination 'platform=iOS Simulator,name=iPhone 17' build test`
- Run the tests before calling a milestone done. Fix warnings as you go.
- Commit at the end of each milestone step with a clear message.

## Start here (M0)

1. Create the Xcode multiplatform project `TomsDaybook` (iOS, macOS, visionOS; iOS first) in this folder, bundle id `com.tomatkins.daybook`, display name "Tom's Daybook".
2. Replace the default asset catalog with `Design/Assets.xcassets`.
3. Add the SwiftData models from SPEC.md section 3 and the `Store` layer.
4. Add app lock (Face ID / passcode) and the starter-data JSON import from Files.
5. Unit tests for cycle logic: a payment belongs to the month the bill is due; yearly bills show only on their renewal date.

## Layout (planned)

```
TomsDaybook/
  App/            app entry, tab bar, app lock
  Models/         SwiftData models
  Store/          data access, cycle logic, import/export
  Features/
    Bills/
    Spending/
    Receipts/
    Overview/
    Settings/
  Export/         PDF and CSV builders
  Shared/         formatting, colors, components
Widgets/          WidgetKit extension and App Intents
Tests/
```
