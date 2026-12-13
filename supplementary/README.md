# Supplementary screenshots (captured 2026-11-29, emulator, controlled-setting build)

Old shots in `screenshots/ui/` are untouched. RETAKE = replaces a stale shot of the same name; NEW = add.

| File | Type | Where to place it |
|---|---|---|
| di-route.png | RETAKE of di-route | Driver Inbound route figure; shows "Within 30 m of your route" |
| di-requests.png | RETAKE of di-requests | Driver Inbound request card (queue #1, mood chip, 30 m auto-accept) |
| pi-preferences.png | RETAKE of pi-preferences | Passenger Inbound preferences (Calm/Lively/Quiet, "within 20 m") |
| pi-points.png | RETAKE of pi-points | Passenger Inbound pickup points, shows distance + warning |
| pi-too-far-20m.png | NEW | Rules-by-setting: inbound 20 m pickup limit alert |
| driver-mic-notice.png | NEW | Mood AI section: microphone notice before going Available |
| driver-mood-sensing.png | NEW | Mood AI section: "Sensing mood..." pill and on-device disclaimer |
| di-paused.png | NEW | Driver matching: pause new requests while a passenger is accepted |
| di-accepted.png | extra | Optional: accept confirmation + passenger pickups panel |
| driver-mood-resolved.png | extra | Optional: outbound with Quiet chip, no requests on route |
| driver-mood-consent.png | extra, DO NOT USE | Dialog text is stale ("10-second clips") - fix the code first |

Not captured: do-confirm-toofar, po-outside-bunzel, admin-ridelogs-grouped, motorcycle mood note.

## Added for Fig. 3.28 and Fig. 3.29

| File | Type | Where to place it |
|---|---|---|
| fig-token-period.png | NEW | Fig. 3.28: admin Semester Period screen (2026 First Semester, Aug 10 to Dec 12, 2026, Save visible) |
| after-token-history.png | NEW | Fig. 3.29: driver Token History, Approved filter, three approved claims with amount, status and date. Replaces images/ui/after-token-history.png, which is also used in the "after the ride" figure |
| after-token-history.png | NEW | Fig. 3.29: driver Token History, Approved filter, three approved claims with amount, status and date. Replaces images/ui/after-token-history.png, which is also used in the "after the ride" figure |

## Retakes and additions for the 2026-11-30 build (main at 64c497b)

All four are full-frame 1280x2856, the same crop as the 640x1428 files in images/ui/ (exactly 2x).

| File | Type | Where to place it |
|---|---|---|
| di-accepted.png | RETAKE | Replaces images/ui/di-accepted.png: Driver Inbound, car driver, "Within 30 m of your route", Quiet pill, AI note, "Passenger pickups: 0 of 1 confirmed", Confirm and Cancel trip |
| do-requests.png | RETAKE | Replaces images/ui/do-requests.png: Driver Outbound, Available on, Live location + Quiet pills, AI disclaimer, two pending requests from USC-TC Bunzel Lobby (to USC TC PORTAL, "on your route") |
| driver-mood-off.png | NEW | images/ui/driver-mood-off.png: microphone denied, Available on, pill "Mood sensing off — microphone permission not allowed." |
| driver-mic-consent.png | NEW | images/ui/driver-mic-consent.png: "Sense the ride mood?" dialog with "Without a detected mood, only passengers choosing Any mood can match." Supersedes the stale driver-mood-consent.png |

## Token Ledger figures (2026-12-13 build)

All 1280x2856 full-frame, status bar showing clock and battery only. Names and USC emails of real accounts are blurred.

| File | Where to place it |
|---|---|
| ledger-profile.png | Driver Profile & Rewards with the Ride Token History button |
| ledger-history-top.png | Ride Token History: Progress (43.43 / 1,800; 29.78 / 300), Previous semesters, Download Token Ledger |
| ledger-history-claims.png | Same screen scrolled: claims by semester with Pending Review, Approved and Dismissed pills, ride, amount, date |
| ledger-pdf.png | Page 1 of the downloaded PDF at 150 dpi, A4 portrait (1241x1754): Summary, Grand total, start of approved rides. CES Points show 0 because the approved total is under 100 tokens |
| admin-users.png | Admin Records and Setup > Users, Drivers filter, token total per driver |
| admin-driver-ledger.png | Admin read-only driver ledger (View only, no download button) |
Not captured: the optional pending card with View Token Ledger on Token Claims.
