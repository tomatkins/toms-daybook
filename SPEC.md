# Tom's Daybook — App Spec v0.1

*Drafted Dec 17, 2026. Owner: Tom Atkins.*

## 1. What this is

A private, local-only personal finance app for one person. It replaces the "Tom's Budget" spreadsheet and the budget dashboard with a native app that lives on the iPhone, with widgets and reminders that keep bills and spending in front of me every day.

**Goals**

1. Never miss a bill. See what's due, what's paid, and what's left this month at a glance.
2. Log spending in seconds, including scanning receipts.
3. Keep personal and business (High Strung Productions, CSJ) money separate for taxes.
4. Export clean PDFs for my records, my accountant, and HSP expense reports.

**Principles**

- **Local-first and private.** No backend, no accounts, no analytics, no third-party SDKs. Data never leaves the device unless I export it or turn on iCloud sync.
- **iOS first.** macOS and visionOS share the same code and data model and follow later.
- **Yearly costs stay yearly.** A yearly bill shows its full price on its renewal date. It is never divided into a monthly figure.
- **A payment belongs to the month the bill is due,** not the day I paid it. Paying December's bills on Nov 30 counts for December.

## 2. Platforms and tech

| Area | Choice |
|---|---|
| Language / UI | Swift, SwiftUI, one multiplatform Xcode project |
| Targets | iOS (v1), then macOS, then visionOS |
| Storage | SwiftData, stored in a local SQLite file on device |
| Sync | None in v1. Optional later: CloudKit private database, off by default |
| Widgets | WidgetKit, with App Intents for interactive "Mark paid" |
| Reminders | Local notifications (UserNotifications) |
| Receipts | VisionKit document camera + on-device Vision text recognition |
| Lock | LocalAuthentication (Face ID / Touch ID / Optic ID) |
| PDF | SwiftUI views rendered to PDF (ImageRenderer / PDFKit), shared through the share sheet |

Set the minimum OS versions when the Xcode project is created, using the current SDKs.

If SwiftData gets in the way (complex queries, migrations), GRDB on a plain SQLite file is the fallback. Keep all data access behind a small `Store` layer so this choice can change without touching views.

## 3. Data model

All money values are `Decimal`. All dates are calendar dates in the device's time zone unless noted.

**Category**
- `name`, `group` (Personal, Childcare, Everyday, High Strung Productions, AI & dev tools, Business, Debt, Savings), `entity` (Personal, HSP, CSJ, Apps), `kind` (fixed, flexible, savings, income), `monthlyBudget?`, `color`, `sortOrder`, `isArchived`

**Bill** — something I pay on a schedule
- `name`, `category`, `entity`
- `amount?` (nil = varies, e.g. Capital One)
- `frequency`: monthly, every 3 months, yearly
- `dueDay` (1–31, clamped to month length) for monthly and every-3-months bills
- `nextDueDate` for yearly and every-3-months bills
- `payee/account note`, `autopay` (bool), `notes`, `isActive`

**Payment** — one bill paid for one cycle
- `bill`, `cycle` (year + month the bill is due), `amount`, `paidOn`, `paidFrom` (account, optional), `note`
- Unique per (bill, cycle). Tapping "Mark paid" creates one; tapping again deletes it.

**PaymentMethod** — what I paid with
- `name` (Broadview debit, Capital One card, Target card, NextStep FCU, Cash…), `kind` (debit, credit card, bank transfer, cash), linked `account?` or `debt?`, `isDefault`, `sortOrder`
- **v1: credit card balances stay at $0.** Purchases are tagged with the card so spending by payment method works, but they don't build up a card balance, and starter data brings in every credit card at $0. Running card balances come in a later version.
- Debit and bank purchases come out of the linked account.

**Expense** — day-to-day spending
- `date`, `merchant`, `amount`, `category`, `entity`, `paymentMethod`, `note`, `receipt?`

**Receipt**
- `image` (stored as external data), `recognizedText`, parsed `merchant?`, `total?`, `date?`, `createdAt`

**IncomeSource**
- `name`, `amount`, `frequency` (every 2 weeks, monthly), `nextPayDate`, `entity`
- Monthly average for every-2-weeks pay = amount × 26 ÷ 12. The app also shows the actual paychecks that land in each month, so the two 3-paycheck months are visible.

**Account** — checking and savings
- `name`, `type` (checking, savings), `institution`, latest balance comes from `BalanceSnapshot`

**BalanceSnapshot**
- `account`, `balance`, `asOf`

**Debt** — credit cards and loans with a balance (v1: credit cards start and stay at $0; see PaymentMethod)
- `name`, `type`, `balance` (latest, from `DebtSnapshot`), `dueDay`, `minimumPayment?`, linked `bill?`

**DebtSnapshot**
- `debt`, `balance`, `asOf` — so payoff progress can be charted over time

## 4. Screens (iOS)

Tab bar: Bills, Spending, Receipts, Overview, with a big **+** for quick entry. Settings from the Overview toolbar.

### 4.1 Bills (home tab) — the most important screen

- **Month switcher** at the top: ‹ December 2026 ›. Opens on the month I'm about to pay (today + 5 days).
- **Progress ring**: "$1,434.69 of $3,831.01 paid · $2,396.32 still due · 4 of 20 bills".
- **List grouped by due day** (1st, 2nd, 6th…), each day showing its total. Bills with no fixed day go in an **Any day** group at the end. Yearly bills appear in the month they renew, labeled "yearly".
- Each bill row: round **Mark paid** button, name, amount, small bar showing size relative to the biggest bill. Paid rows show a checkmark, strikethrough, and "paid Nov 30".
- Bills with a varying amount (Capital One) ask for the amount when marked paid.
- A **Today** divider. Days already past are faded; the next unpaid day is labeled **Next up**.
- Swipe actions: Mark paid, Edit bill, Skip this month.
- Filter chips: All / Personal / HSP.

### 4.2 Quick entry — the fastest path, one screen with a few big buttons

Opened from the big **+** button, the Lock Screen / Control Center control, or the Action button.

- Two large buttons at the top: **Scan receipt** and **Type it in**.
- **Type it in:** number pad for the amount first, then one row of big buttons for **what I paid with** (Broadview debit, Capital One, Target, Cash — my most-used first), then one row of my 6 most-used categories. Merchant and note are optional. Date defaults to today. Target: logged in under 5 seconds, three taps after the amount.
- **Scan receipt:** camera → on-device AI fills in merchant, total, date and a suggested category (see 4.4) → I tap the payment method and **Save**. Anything the AI wasn't sure about is highlighted for me to check.
- The last payment method used is preselected.

### 4.3 Spending

- This month's spending by category, against each category's budget, with what's left.
- **By payment method:** this month's totals for each card and account, with credit-card spending called out ("$412 on credit cards this month").
- Searchable list of expenses, filterable by category, entity, payment method and month.

### 4.4 Receipts

- **Scan** → VisionKit document camera → Vision text recognition on device → Apple's on-device foundation model (Apple Intelligence, Foundation Models framework) turns the text into structured fields: merchant, total, tax, date, line items, and a suggested category from my list → confirm sheet → saves an Expense with the receipt attached.
- On devices or languages without Apple Intelligence, fall back to Vision text recognition plus simple rules (largest amount near "TOTAL", first line as merchant, date patterns).
- Everything runs on device. No receipt text or image leaves the phone.
- Gallery of receipts by month; tapping one opens the image and its expense.
- Unfiled receipts (scanned but not confirmed) are shown at the top.

### 4.5 Overview

- Income / spending / left over this month.
- Ring chart: where each month's income goes, by group.
- Accounts with latest balances and total.
- **What you owe**: each debt's balance as a bar, with a small payoff-over-time line from its snapshots.
- Yearly renewals in the next 12 months on a timeline.
- Quick actions: Update a balance, Log a debt payment.

### 4.6 Settings

- Bills editor, categories editor, payment methods, income sources, accounts, debts.
- App lock (on by default), notification times.
- Import starter data (JSON), export (PDF and CSV), back up the database file to Files.

### 4.7 Look and feel — sunny, optimistic, within Apple's HIG

Colors come from the app icon (sunrise over blue water). They live in `Design/Assets.xcassets` as named colors with light and dark variants. Drag that catalog into the Xcode project.

| Name | Light | Dark | Use it for |
|---|---|---|---|
| `AccentColor` / `DeepSea` | #1B5FA6 | #5BB8EA | App tint: buttons, links, selected tab, toggles, the Quick entry **+** button. 6.5:1 on white, 7.7:1 on dark. |
| `SeaBlue` | #3AA6DD | #3AA6DD | Bank and debit spending in charts, decorative fills. Never text. |
| `SunriseCoral` | #FF8A5C | #FF8A5C | Credit card spending in charts, "due soon" chip fills (dark text on it). |
| `SunriseCoralText` | #B8481C | #FF8A5C | Coral **text and symbols**, like "Due in 3 days". 5.3:1 on white. |
| `SunriseGold` | #FFC94D | #FFC94D | Paid-progress ring, "upcoming" highlights. Fill only, never text. |
| `SunCream` | #FFF4D6 | #2E2618 | Hero card behind "Left this month", empty states. Use sparingly. |
| `ReflectionGold` | #FFE3A3 | #FFE3A3 | Small accents only. |

**Sunrise gradient** (`SunriseCoral` at top → `SunriseGold`): widget backgrounds, the top of the Bills screen header, onboarding, and the header band of PDF exports. Text on it is dark (`.primary` in light mode). Don't put gradients on cards or buttons.

**Rules (HIG):**
- Text uses system colors only (`.primary`, `.secondary`, `.tertiary`). Brand colors are for tint, charts, chips and highlights.
- Backgrounds use system backgrounds (`systemBackground`, `secondarySystemBackground`, grouped styles) so Dark Mode and Increase Contrast work for free.
- Status always pairs color with a symbol and a word, never color alone: **Paid** = `systemGreen` + `checkmark.circle.fill`; **Overdue** = `systemRed` + `exclamationmark.circle.fill`; **Due soon** = `SunriseCoralText` + `clock`; **Upcoming** = `.secondary` + `calendar`.
- Charts: bank/debit = `DeepSea`, credit = `SunriseCoral`. Blue vs orange, with different lightness, so it reads for color-blind users too.
- Type: SF Pro with Dynamic Type text styles (`.largeTitle` for "Left this month", `.title2` for amounts). Money in `.monospacedDigit()` so columns line up.
- Symbols: SF Symbols only, hierarchical rendering tinted with the accent.
- Motion: gentle and short (spring on Paid check-off, count-up on totals). Off when Reduce Motion is on.
- Touch targets at least 44×44 pt. Quick entry buttons are bigger, 64 pt tall.
- App icon: `Design/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png` (1024×1024, square, opaque; iOS rounds the corners). Dark and tinted icon variants can come later.

## 5. Widgets

| Widget | Shows |
|---|---|
| Small | Next unpaid bill: name, amount, due date |
| Medium | Bills due in the next 7 days with **Mark paid** buttons (App Intents), plus the paid ring |
| Lock Screen (circular) | Share of this month's bills paid |
| Lock Screen (rectangular) | Left this month, or next bill |
| Control Center / Lock Screen control, Action button | Opens Quick entry (App Intent) |

Widgets read the same store through an App Group container.

## 6. Notifications

- The day before each bill is due, at a time I choose: "Capital One due tomorrow".
- The morning a bill is due, if it's still unpaid.
- Optional weekly summary on Sunday evening: bills next week, spending this week.
- No notification for bills already marked paid.

## 7. Export (PDF first)

All exports go through the share sheet (save to Files, AirDrop, email).

1. **Monthly statement PDF**: bills paid and unpaid for the month, spending by category, income, balances, receipts appendix (thumbnails).
2. **HSP expense report PDF**: everything tagged HSP for a date range, grouped by category, with receipt images. For taxes and the accountant.
3. **Yearly summary PDF**: totals by group and entity, yearly bills, debt payoff progress.
4. **CSV export** of expenses, payments and bills.
5. **Full backup**: the database file plus receipt images as one archive.

PDF pages are built as SwiftUI views (letter size), so they match the app's look.

## 8. Import

- **v1:** Starter-data JSON, which carries over today's bills, categories, income, accounts and debts from the spreadsheet, with credit card balances set to $0. The file is kept out of this repo for privacy and imported on device from Files.
- **Later (v2):** Bank and card statements (CSV/OFX first, PDF later), with matching to existing bills and expenses.

## 9. Privacy and security

- App lock with biometrics on launch and after 1 minute in the background.
- Data file uses complete file protection.
- No network calls in v1. No analytics or crash-reporting SDKs.
- Receipt text recognition runs on device only.
- Exports are created only when I ask, and are deleted from the app's temp folder after sharing.

## 10. Build order

| Milestone | Scope |
|---|---|
| M0 | Xcode multiplatform project, SwiftData models, `Store` layer, app lock, starter-data import |
| M1 | **Bills tab**: month switcher, grouped list, mark paid / undo, progress ring, varying amounts |
| M2 | Notifications for due bills; Small and Medium widgets with Mark paid |
| M3 | Quick entry screen, payment methods, Spending tab with budgets and by-payment-method totals |
| M4 | Receipts: scan, on-device AI extraction, confirm, attach |
| M5 | Overview tab: income, ring chart, accounts, debts, renewals |
| M6 | PDF exports (monthly statement, HSP report, yearly summary) and CSV |
| M7 | macOS app (sidebar layout, menu bar extra with next bill) |
| M8 | visionOS app |
| Later | Optional iCloud sync, bank statement import |

## 11. Out of scope for v1

Bank connections, shared/family use, investments, multi-currency, cloud backend.

## 12. Open questions

1. Capital One: set a planned monthly payment, or keep "varies"?
2. Should flexible categories (groceries, dining, gas) have weekly budgets as well as monthly?
3. Which account pays which bills (for "paid from")?
4. Notification time of day.
