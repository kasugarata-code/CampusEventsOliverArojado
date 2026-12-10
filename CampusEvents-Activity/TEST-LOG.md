# TODO 12 · Test Log and Reflection

Name: Mark Oliver Arojado  Section: COM 245  Date: 12-7-2026

Device or emulator used (name and API level): Medium Phone API 37.0 (AVD), API 37
Does it have a map app? (yes / no / tested both): Not tested directly; the self-check intercepted the map Intent

## Self-check result

LabSelfCheckTest: 8 / 8 passed on Medium Phone API 37.0 (AVD) after updating Espresso to 3.7.0.

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila | Passed (self-check t05) | Yes |
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 | Passed (self-check t06) | Yes |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form | Passed (self-check t01) | Yes |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form | Passed (self-check t02) | Yes |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form | Passed (self-check t03) | Yes |
| 6 | Missing data | Details launched without extras | Seats unavailable · Venue unavailable · map button disabled | Passed (self-check t07) | Yes |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open | ACTION_VIEW geo URI verified; launch intercepted by self-check t08 | Yes (Intent verified) |

Screenshots attached (file names): ______________________

## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?
3. How does the receiver tell **0 seats** apart from **missing** seat data?

> The app uses an explicit Intent for Event Details because the sender names the exact Activity in this app. The venue is handed to a map app with an implicit ACTION_VIEW Intent, so Android can choose an app that handles the geo URI. The receiver uses -1 as the missing-seat default, which keeps a real value of 0 distinct from absent data. The 8 automated self-checks passed on the API 37 emulator. The map test verified the ACTION_VIEW intent and encoded geo URI with a test interceptor, so opening an installed Maps app was not tested directly.
