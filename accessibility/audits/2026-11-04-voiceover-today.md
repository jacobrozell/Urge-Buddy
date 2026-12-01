# VoiceOver simulator pass — Today + daily check-in

**Date:** 2026-11-04 (skill proof run executed 2026-12-01)  
**Scope:** Today tab → daily check-in sheet → tap **Free today** for Alcohol  
**Method:** idb AX tree walk (`idb ui describe-all --json --nested`), not physical VoiceOver audio.

Does **not** replace Jacob’s device sign-off in [docs/release/todo.md](../docs/release/todo.md).

## Environment

| Item | Value |
|------|--------|
| Simulator | iPhone 17, iOS 26.5, UDID `D6E88C26-060A-4FF9-B5ED-8A25F6379A5B` |
| App | `com.jacobrozell.TrackBoth` (Urge Buddy 1.0.0), fresh install |
| Launch args | `-ui_testing -skip_onboarding -seed_demo` |
| idb | `idb ui describe-all --json --nested --udid <UDID>` |
| Adjunct | `testVoiceOverTodayAndCheckIn` (XCTest) passed on same simulator |

**Note:** On a concurrent iOS 27.0 iPhone 17 boot, idb returned an empty application node until using the 26.5 simulator with an active companion socket.

## Swipe script — Today (top to main controls)

1. **Add something** — button (`today.add`)
2. **Today** — heading
3. **Tuesday, December 1, 2026** — static text
4. **Daily check-in, Check in · 2 things left · about 10 seconds** — button (`today.checkInBanner`)
5. **Urge surfing. An urge rises and passes, like a wave.** — button (`today.urgeSurfing`) + **Dismiss**
6. **Quitting** — heading
7. **Alcohol, 8 days free, 16 hours 30 minutes into day 9 · $176.00 saved, Next: 14 days (in 6 days)** — single button (`today.viceCard.*`); clock and savings are not separate stops
8. **Social media, 6 days free, …** — single vice button
9. **Cutting back** — heading; **Smoking** cut-back card + stepper
10. **Building** — heading; habit toggles and combined habit rows
11. **I'm having an urge** — button (`today.sosButton`)
12. Tab bar group (Today / Progress / Settings)

## Swipe script — after opening check-in

1. **Sheet Grabber** — “Double tap to collapse the sheet.”
2. **Close**
3. **Daily check-in** — heading
4. Per vice: section title (static text) → **Free today** / **I slipped** (identifiers `checkIn.free.*`, `checkIn.slipped.*`)
5. Cut-back **Smoking** amount button (`checkIn.amount.*`, value e.g. “3 cigarettes”)
6. **How are you feeling?** — heading + mood chips (**Rough** … **Great**)
7. Note field (`checkIn.note`, value placeholder “Anything on your mind? (optional)”)
8. **Having an urge right now?**
9. **Done** (`checkIn.done`)

## Findings

| Severity | Location | Finding | Evidence |
|----------|----------|---------|----------|
| — | Today — Alcohol card | **Pass:** one button; label includes name, “days free”, clock in plain language (“16 hours 30 minutes”), savings, next milestone | Dump label on `today.viceCard.*` |
| — | Check-in — Free today | **Pass (XCTest):** after tap, accessibility line includes “Selected”; **idb gap:** `describe-all` does not emit trait flags, so tree-only passes cannot prove “selected” | `testVoiceOverTodayAndCheckIn` passed; no “Selected” string in JSON dumps |
| Low | Today — habits | Duplicate focus stops: separate 44pt toggle and wider row for the same habit (e.g. **Drink water** button + **Drink water, 5 of 8 glasses · 2-day run** button) | Today dump items 15–16 |
| Low | Today — cut-back | **Smoking** appears as cut-back card button and again on amount stepper control | Today dump items 12–13 |
| Nit | Vice cards | Clock uses “hours / minutes” in AX label (good for TTS); device should confirm abbreviations do not appear on live VoiceOver ([#26](../../ongoing/1.0.0-review-fixes.md#26-clock-spoken-as-abbreviations)) | Alcohol label in dump |

## Device follow-up

- Whether **Selected** is announced on **Free today** with default verbosity (XCTest asserts trait; audio not captured here).
- Spoken form of time units on vice cards (**#26**).
- Headings rotor order and whether duplicate habit controls feel redundant when swiping on device.
- SOS, lock screen, celebration, urge ride, onboarding (out of scope for this pass).

## Commands (repro)

```bash
UDID=D6E88C26-060A-4FF9-B5ED-8A25F6379A5B
xcrun simctl uninstall "$UDID" com.jacobrozell.TrackBoth
xcrun simctl install "$UDID" /path/to/UrgeBuddy.app
xcrun simctl launch "$UDID" com.jacobrozell.TrackBoth -ui_testing -skip_onboarding -seed_demo
idb ui describe-all --json --nested --udid "$UDID"
# tap check-in banner center, then checkIn.free.* center; dump again
```

Skill: [`DaRules/skills/voiceover-pass/SKILL.md`](../../../../DaRules/skills/voiceover-pass/SKILL.md) · [workspace doc](../../../../workspace/voiceover-pass.md)