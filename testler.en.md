[Eray Ülgen](README.en.md)  ·  [Türkçe](testler.md) · **English**

# Project test results

**18 December 2026** · Local development builds with sample data

These results cover the scenarios described below. Each project that required PostgreSQL ran against a separate test database.

## [Masora](projeler/masora.en.md)

**Playwright · Chromium 7/7, WebKit 7/7.** The same seven scenarios ran on both browser engines.

Six scenarios passed on the first Chromium run. The participant test timed out because it tried to type before opening the nickname editor. In a separate copy of the test, I initialized the order stations, opened the editor and checked for confirmation inside the dialog. I reran that scenario on Chromium and used the updated test for the WebKit run. No application code changed.

- A diner joined a table via QR code. The order went to the kitchen, reached the table and was settled at checkout.
- Two browsers displayed the same cart. Each diner could edit only their own items.
- Other scenarios covered handing over control, approving late arrivals, keeping drafts private, managing participants and editing item options.

**Earlier run** · On 10 November 2026, 15 Playwright tests passed on both Chromium and WebKit in GitHub Actions. The December run covers a different selection of scenarios. The counts are reported separately.

## [ShiftSync](projeler/shiftsync.en.md)

**Jest · 28 of 28 attendance tests passed.** A clock-in 11 minutes before a shift was rejected. A clock-in 10 minutes before was accepted. Tests also covered duplicate clock-ins, expired codes, codes from a different branch and early departures. The attendance service tests used simulated database responses.

## [Ramazan İnanç Hair Art Studio](projeler/ramazan-inanc.en.md)

**8 of 8 scheduling tests passed.** Tests covered service length, breaks, blocked hours and gaps between bookings. For example, the calendar did not offer an hour-long service in a 15-minute gap.

**5 of 5 PostgreSQL tests passed.** Two simultaneous online requests for one stylist and time slot produced one appointment. The tests also covered deliberate staff overrides, waiting list offers, competing approval and cancellation requests, and duplicate events when a slot reopened.

## [SATIR BACKS](projeler/satir-backs.en.md)

**Both verification scripts passed.** The menu check covered the content model and staff permissions. Submitting the same reservation twice returned the same reference and created one record. Reusing the submission ID with different details triggered an error. Reservation checks ran in preview mode.

## [AI-Powered Life Coach](projeler/yasam-kocu.en.md)

**24 of 24 unit tests passed.** The Node.js checks covered guest sessions, language settings, saving recommendations and sharing results.

**18 of 18 interface tests passed.** Eight Vitest files covered the analysis, results, sign-in and profile screens, among others. These checks cover the web app only. The mobile app and mood prediction accuracy were outside the scope of this run.

[← Profile and projects](README.en.md)
