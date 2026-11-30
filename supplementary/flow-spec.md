# SanCarGo — runtime flow spec (derived from source only)

Sources read: `lib/`, `functions/src/`, `firestore.rules`, `storage.rules`, `firebase.json`. No manuscript/README/diagram used.
**Updated 2026-11-29 to match `master` at `a35dad4`; the mood policy, the microphone-permission behavior, and the alternative drop-off count were updated 2026-11-30 to match `64c497b`** (the "controlled setting" rules: Bunzel Building geofence, 30 m route match, 20 m inbound pickup, 30 m outbound drop-off confirm, new mood AI, pause-requests, route-aware notifications). Line numbers in flows 4-11 predate the update and have drifted; use them as pointers, not exact. Rules and values below are re-verified.
Where a comment and the code disagree, the code is followed and the conflict is listed in **§ Code-vs-comment conflicts** at the end.

**Tags:** `[U]` user · `[C]` app (client code) · `[S]` server (Cloud Function or Firestore/Storage rule) · `[A]` admin.
**Paths** are relative to repo root. `file:line` = first line of the step. Cloud Functions region is `asia-southeast1` throughout.
**Markers:** `NOT IMPLEMENTED` = looked for, not in code. `UNCLEAR` = code does not settle it.
**Realtime Database:** `firebase.json` has no `database` block and no RTDB rules file exists. Live location, deviations and all state are in Firestore. (`NOT IMPLEMENTED`: RTDB.)

## Constants used across flows (`lib/models/ride_match.dart`, `functions/src/geofence.ts`, `lib/models/live_driver_location.dart`)

| Name | Value | Where used |
|---|---|---|
| `kRouteMatchRadiusMeters` | **30 m** | pickup (inbound) / drop-off (outbound) must be within this of the driver's **remaining** route (projected ahead, `RouteGeometry.distanceAheadOnPolylineMeters`, so a point already passed does not count) to be shown/auto-accepted. Client display filter, mirrored server-side for push alerts only (`notification-route.ts`, 30 m) — ride_match.dart:3 |
| `kInboundPickupAcceptanceMaximumMeters` / `INBOUND_PICKUP_ACCEPTANCE_MAX_METERS` | **100 m** straight-line, driver→pickup (inbound) | client `canAcceptInboundPickup` and server gate `too-far` via `pickupAcceptanceMaxMeters(direction)` (geofence.ts:108-115, match-ride-eligibility.ts) |
| `kOutboundPickupAcceptanceMaximumMeters` / `OUTBOUND_PICKUP_ACCEPTANCE_MAX_METERS` | **400 m** straight-line, driver→Bunzel pickup (outbound) | same two gates, outbound branch |
| `kPassengerPickupRequestMaximumMeters` | **20 m**, passenger→selected pickup point (**inbound only**). Server-enforced as `INBOUND_PICKUP_MAX_METERS` in `create-ride-request.ts:30`. Outbound has no distance rule: the passenger must be **inside the Bunzel Building polygon** | ride_match.dart, create-ride-request.ts |
| `kInboundPickupNotificationMinimum/MaximumMeters` | 60 / 100 m | defined in ride_match.dart with `isInNotificationWindow` — **never called anywhere**; dead constants. The real push rule is `evaluateMatch` + along-route check (Flow 4 step 13; conflicts #1) |
| `kOffRouteRerouteThresholdMeters` | 75 m | reroute trigger ride_match.dart:8,45 |
| `kPeriodicRerouteMovementMeters` | 50 m | reroute trigger ride_match.dart:17,46 |
| `kMinimumRerouteInterval` | 15 s | reroute throttle ride_match.dart:18,44 |
| `kTripCompletionMaxMetersFromEndpoint` | 150 m | **inbound** Complete Ride only (driver outside the polygon but ≤150 m of Bunzel still passes; null GPS ⇒ passes) |
| `kOutboundDropOffConfirmMaxMeters` | **30 m** | outbound "Confirm drop-off" button appears only within this of that passenger's drop-off; **null GPS ⇒ hidden** (`canConfirmOutboundDropOff`, fail-closed, unlike inbound completion) |
| Passenger reroute throttle | move ≥ 50 m AND ≥ 15 s since last (unless forced) | passenger_inbound.dart:592, passenger_outbound.dart:687 |
| `LiveLocationPolicy` | min interval 5 s, heartbeat 30 s, min movement 10 m | live_driver_location.dart:68-70 (publish gate in `DriverAvailabilityService.updateLocation`, driver_availability_service.dart:152) |
| Driver GPS stream | high accuracy, interval 5000 ms, distanceFilter 10 m | driver_inbound.dart:248, driver_outbound.dart:256 |
| Passenger GPS stream | high accuracy, interval 1000 ms, distanceFilter 2 m | passenger_inbound.dart:236, passenger_outbound.dart:500 |
| Pending-preference widen window | 2 min after request `created_at` | passenger_inbound.dart:205, passenger_outbound.dart:219 |
| Passenger request re-read from server | every 5 s | passenger_inbound.dart:328, passenger_outbound.dart:354, live_tracking_service.dart:108 |
| Driver assigned-request server re-read | every 5 s (outbound only) | driver_outbound.dart:481 |
| Vehicle seats | 1..`capacity` on user profile (registration validates `capacity` int 1..6); default = category default | driver_menu.dart:146, firestore.rules:93-95 |
| Mood classes | stored `loud`, `chill`, `quiet` (+ `unknown`); **shown as Lively / Calm / Quiet** (`MoodLabelX.displayName`: loud→Lively, chill→Calm) | firestore.rules, models/mood.dart |
| Mood sensing | New on-device AI (YAMNet embedder + arousal head + speech/music rule), **continuous 5.3 s audio windows** (84,720 samples at 16 kHz); a tag must be confirmed by `confirmWindows` = 2 consecutive windows (`tag_confirmer.dart`). Replaces the old 10 s / 20 s CNN + smoothing (those files and `mood_config.dart` are deleted) | `services/mood/mood_ai_config.dart`, `mood_analyzer.dart`, `tag_confirmer.dart` |
| Mood lock | sensing stops and the mood is **locked the moment a request is accepted** (not at pickup); lifts only if every accepted request is cancelled before pickup | `models/mood_lock.dart` (`moodIsLocked`) |
| Token regulator / caps | ÷5; 300 tokens per configured semester; 1,800 lifetime; early drop-off flat 1 token | `functions/src/ride-tokens.ts`, `calculate-ride-tokens.ts:400-405` (values per ride-tokens.ts; `applyCaps` body not re-read this pass — UNCLEAR on exact constants, see Flow 13) |
| Chat after ride | participants may send for 1 day after `completed_at`; messages carry `expires_at` 15–16 days | firestore.rules:255,268-269 |
| Geofence polygon | **4-vertex polygon around the Bunzel Building only** (no longer the campus perimeter), mirrored in `lib/constants/locations.dart` (`kUsctcCampusBoundary`) and `functions/src/geofence.ts:24-29`. Inside = outbound, outside = inbound | direction |
| Bunzel Lobby anchor | 10.351902, 123.913608 (`BUNZEL_LOBBY`, `kUsctcBunzel`). Server accepts a request's Bunzel pickup/destination only within **5 m** of this (`BUNZEL_ANCHOR_TOLERANCE_METERS`) | `geofence.ts`, `create-ride-request.ts:32` |
| Session | signed in until **7 days idle** (`SessionService.maxIdle`, local `SharedPreferences`, refreshed on launch/background/login) | session_service.dart |

Request lifecycle (field `requests/{riderUid}.status`): `pending → accepted → picked_up → completed`; side exits `cancelled`, `terminated_early`. The request document id **is the passenger uid** (one live request per passenger, document re-used each ride): firestore.rules:489, create-ride-request.ts:70.

---

## 1. Registration

**Entry:** `/welcome` → `/login` → "Create account" `login_screen.dart:338` → `/register` `register_screen.dart` (`RegisterScreen`, state class page logic l.54-110). Also entered in "correction" mode from Pending screen (`pending_screen.dart`, "Correct and resubmit") or `home_screen.dart:160` (`_correctDeniedRegistration`).

**Exits:** success → `/login` (register_screen.dart:529); error → stays on form with alert; discard dialog (l.298-317) → back.

Steps
1. `[C]` Splash 5 s timer then `OnboardingService.hasSeenWelcome()` → `/welcome` if not seen on this device else `/login` — splash_screen.dart:22,49-55.
2. `[U]` Welcome carousel (4 slides, Skip) → `markWelcomeSeen()` → `/login` — welcome_screen.dart:67-75. `replay` mode only pops.
3. `[U]` Choose role Passenger or Driver (`UserRole`); page 1 fields: first name, middle (optional), last name, USC email, password, confirm.
4. `[C]` Page-1 validity — register_screen.dart:66-77: first/last name non-blank; email matches `^[^@\s]+@usc\.edu\.ph$` (case-insens., `registration_request.dart:16`); password length **≥ 6**; confirm == password (skipped in correction mode).
5. `[U]` Driver only: vehicle class/type (11 categories + 2 legacy; `VehicleCategories`), fuel type (`gasoline`/`diesel`), plate, OR no., CR no. — all three non-blank, l.92-96. Seats come from profile capacity later, not from this form (see Flow 3).
6. `[U]` Pick documents. Required list `registration_document.dart:72-86`: USC ID, Study Load (`enrollmentProof`), Parent's Permit for everyone; Driver adds driver's licence, OR/CR, MVP pass; **motorcycle** drivers add `secondHelmet`. Allowed: pdf/jpg/jpeg/png, max 5 MB (`registration_document.dart:60-69`, `registration_document_service.dart:21-81`).
7. `[U]` Tick terms and liability waiver. `_canSubmit` (l.106) = fields valid ∧ terms ∧ waiver ∧ all documents selected.
8. `[C]` `_register` register_screen.dart:462: re-validate form (l.463), terms (l.467), documents (l.471) else toast/alert and stop.
9. `[S]` `createUserWithEmailAndPassword` (Firebase Auth) l.491. Error → `_authError` l.544 + `_deletePartiallyCreatedUser` (cleanup l.531-538).
10. `[C]→[S]` `RegistrationDocumentService.uploadAll` to Storage `registration_documents/{uid}/{type}/document` (l.501; path enforced by `firestore.rules:46-50` and `storage.rules:50-75`).
11. `[C]→[S]` write `registration_requests/{uid}` with `status:'pending'`, `schema_version:3`, paths, `terms_accepted`, `waiver_accepted`, vehicle fields (`_registrationData` l.366-411; write l.513-516). Rule `firestore.rules:437-448`: `uscAccount()`, id == uid, email == token email, role ∈ {passenger,driver}, status pending, `validStoredRegistration` (driver: capacity int 1..6, fuel gasoline/diesel, plate/OR/CR strings, motorcycle ⇒ second_helmet path).
12. `[C]` `sendEmailVerification()` l.519 (failure swallowed — login can resend). `signOut()` l.524. Toast, route `/login` l.529.
13. `[A]` Review in Flow 15 (Registrations). `[S]` `notifyRegistrationDecision` (notifications.ts:604) pushes on status change to approved/denied/suspended.
14. No `users/{uid}` document is created at registration — it is created by the admin's approve/deny batch (registrations_tab.dart:222-248). **No `users` doc exists until an admin acts.**

Decisions
- Denied applicant: Pending screen → "Correct and resubmit" → `_resubmitCorrection` l.413-460 → single batch: update `users/{uid}` status→pending, update `registration_requests/{uid}` (allowed keys only, rules l.454-476) — back to pending.
- Failure at any of steps 9-11 deletes the Auth user and uploaded files (cleanup l.339-351).

Data: Auth user; Storage `registration_documents/{uid}/*`; `registration_requests/{uid}`.

---

## 2. Login

**Entry:** `/login` `login_screen.dart` `_login` l.32-69. **Exits:** `/home` (success) l.56; stay with alert (error); `/register`.

1. `[U]` Enter USC email + password. Reset password link → `_resetPassword` l.100-114.
2. `[C]` `signInWithEmailAndPassword` with **20 s timeout** l.32-69. Errors mapped by `_readableAuthError` l.71-87.
3. `[C]` If `emailVerified == false`: resend verification email, `signOut`, alert, stay — l.32-69.
4. `[C]` Success → `pushNamedAndRemoveUntil('/home')` l.56. **Login does not check approval, role or suspension.**
5. `[C]` `HomeScreen._bootstrap` `home_screen.dart:36-144` (15 s timeouts on reads) decides destination:
   - `users/{uid}` exists and `role=='admin'` and approved → `AdminDashboard` l.62-68 (Flow 15).
   - `role` driver/passenger and `approved==true` and status approved → `AppShell` l.70-80 (initial mode = driver if account has driver role else passenger — `AccountRoles.fromProfile`; mode switch toggle in AppShell l.324-335).
   - `status` suspended or denied → status screen l.82-85 with `review_reason`.
   - no `users` doc → reads `registration_requests/{uid}` l.89-120: pending → `PendingScreen`; denied/suspended → status screen (+ `_correctDeniedRegistration` l.160-203 for resubmit).
6. `[C]` `AccountStatusGuard` (widgets/account_status_guard.dart:37-94, wraps the app, main.dart:81-85): live listener on `users/{uid}`; if `status=='suspended'` → redirect to `/home` unless the user has a `picked_up` request (passenger: `requests/{uid}.status=='picked_up'`; driver: any request with `driver_uid==uid` and `picked_up`); on read failure it redirects anyway l.80-85.
7. `[C]` First-time tour: `AppShell._maybeStartTour` app_shell.dart:161-180 — once per uid per role (`passenger_tour`/`driver_tour`), skippable, **never while a live ride exists** (checks active request l.255-258 / driver trip l.317). Driver ⇄ Passenger mode switch is blocked while the driver has an `accepted`/`picked_up` request (app_shell.dart:324-334, snackbar "Finish the active driver trip…").
8. `[C]` Splash→welcome only the first time per device (see Flow 1 step 1).

Data read: `users/{uid}`, `registration_requests/{uid}`. Written: none (verification email only).

---

## 3. Driver Menu

**Entry:** Home tab "Start Driving"/"Continue Active Trip" `home_tab_content.dart:88` (`_openDriverMode`, l.80-140) → `DriverMenu` `driver_menu.dart`; `_startRide` l.185-316. **Exits:** `DriverOutbound` (l.290-293), `DriverInbound` (l.299-302), or active-trip resume (l.208-214).

1. `[C]` Active-trip shortcut (home_tab_content.dart:80-140): if driver has an active request, reads `driver_availability/{uid}` + `users/{uid}`, opens `DriverOutbound`/`DriverInbound` by that request's `direction` with `seats = availability.capacity ?? profile.capacity ?? 1`.
2. `[C]` `_loadVehicleCapacity` l.108-161: cached `users/{uid}` then 12 s server refresh; `_maxCapacity = profile.capacity` (else category default, else 1); `_seats` defaults to `_maxCapacity`.
3. `[U]` Stepper sets seats `1.._maxCapacity` (l.363). Optional note field.
4. `[U]` "Confirm and check my location" → `_startRide` l.185.
5. `[C]` Query `requests where driver_uid==uid` (12 s timeout) l.192-196; if any is `accepted`/`picked_up` → `pushReplacement` to the matching driver screen with `seats=_maxCapacity` l.205-216 (**seats chosen in step 3 is ignored in this branch**).
6. `[C]` Location: service on? else `requestService` l.221-227 (alert "Please enable location services."); permission denied → alert l.228-234.
7. `[C]` `changeSettings(high, 5000 ms, distanceFilter 0)` l.251; `getLocation()` **20 s timeout**, fallback to latest streamed fix, else `_firstStreamedFix` **15 s** → timeout alert l.257-268, 304-310.
8. `[C]→[S]` `TripDirectionService.classify(here)` l.272 → callable `classifyTripDirection` (`classify-trip-direction.ts:35`, requires auth, validates lat/lng finite and in range; returns `{direction, insideCampus}`), **5 s client timeout**; on any failure falls back to local `isInsideUsctc` (`trip_direction_service.dart:42-56`).
9. Decision `direction == outbound` (inside the Bunzel Building polygon):
   - yes → `DriverOutbound(ride)` (`mode:'outbound'`, start=Bunzel) l.285-293
   - no → `DriverInbound(ride)` (`mode:'inbound'`, end=Bunzel) l.294-302
10. Vehicle category and fuel type are **not** read here; they are read from `users/{uid}` later by `calculateRideTokens` (calculate-ride-tokens.ts:279-280) and `DriverAvailabilityService._resolveVehicleKind` (driver_availability_service.dart:34-43).
11. Banner l.420-509 shows a neutral location hint (failure ignored l.102-105).

Data read: `users/{uid}`, `requests` (driver_uid). Written: none.

---

## 4. Driver Inbound — going available and accepting requests

**Entry:** `DriverInbound` `driver_inbound.dart` (`initState` l.129-138). **Exits:** accepted passenger(s) → Flow 5 (same screen); `_switchToOutbound` l.357; `_leaveScreen` l.349; Home.

Listeners/timers started in `initState`
- `_initAndDrawRoute` l.445-547, `_listenToPendingRequests` l.549, `_listenToAssignedRequests` l.1224, `_listenToAvailability` l.184, `_listenToRidePoints` l.173. GPS stream via `_resumeLocationPublishing` l.248. **No periodic timer** on inbound (outbound has a 5 s server re-read).

Steps
1. `[C]` Route: GPS fix (8 s timeout, alert "Enable location to create route." if denied) → `DirectionsService.getRoute(here → Bunzel)` → polyline (`computeRouteAsia` callable preferred, OSRM fallback — `directions_service.dart`). Route failure → toast; retried on next GPS fix if no base route l.305-310.
2. `[C]` Auto-switch: if `_assignedStateReady && _availabilityStateReady && !_driving && _accepted.isEmpty && isInsideUsctc(here)` → `pushReplacement DriverOutbound` after `goOffline()` if available — l.263-269, 357-379.
3. `[U]` Toggle "Available to pick up requests". Disabled while `_driverHere==null` or `_accepted` non-empty (l.1459). `_toggleAvailable(true)` l.1057:
   - no GPS fix → alert "Wait for your location…" l.1059.
   - `[C]→[S]` `goAvailable`: deletes any old `driver_availability/{uid}`, writes new doc `schema_version 4, direction:'inbound', capacity, remaining_capacity=capacity, current_location, destination:Bunzel, status:'available', tracking_active:false, vehicle_kind, created_at, updated_at` (driver_availability_service.dart:48-78). Rule `firestore.rules:175-211,619-620`; `vehicle_kind` from `users.vehicle_type` (motorcycle ⇒ `'motorcycle'` else `'car'`; read failure ⇒ `'car'`).
   - start GPS publishing (`updateLocation` gated by `LiveLocationPolicy`), `_tryAutoAccept`, `_startMoodDetection` l.1087-1090.
   - Toggle off → `goOffline()` deletes the doc, auto-accept off, GPS + mood stop l.1078-1095.
4. `[C]` Mood (cars only): `_startMoodDetection` returns immediately if `_vehicleKind=='motorcycle'`, if already locked (`_moodLocked`), driving, or not Available. Otherwise: a **mic-notice dialog** ("Mood sensing uses your microphone", warns it can interrupt music) is shown before going Available, then the OS mic permission (`ensureMicPermissionForMood`). `setMoodPending(true)` is written to the availability doc first (`mood_pending`), then the service loads (`MoodAiConfig.load`, `buildMoodDetectionService`) and the UI shows a "Sensing mood…" pill until the first label. Label → `_currentMood`; `moodTag` + `moodTag_updated_at` written to the availability doc (moodTag ∈ loud/chill/quiet/unknown; shown as Lively/Calm/Quiet). **Mood locks when the driver accepts the first request** (`_syncMoodLock`): the mic stops and the tag stays for the trip; if every accepted request is cancelled before pickup the lock lifts and sensing restarts. Soft-fail: no mic ⇒ `mood_pending` cleared, no tag, availability unaffected; the driver's screen shows "Mood sensing off — microphone permission not allowed." (while Available, before the first acceptance, cars only). The explanation dialog (`MicConsentDialog`, "Sense the ride mood?") is shown once per phone and not repeated; on return from Settings (`didChangeAppLifecycleState` resumed) the permission is re-checked silently and sensing starts if it is now granted. Without a mood the driver matches only "Any" requests. Sampling only while Available. A reworded AI disclaimer (`AiDisclaimer.text`) is shown with the chip.
5. `[C]` Pending listener l.549-568: `requests where status=='pending' and direction=='inbound'`; keep docs with `rider_uid != me`, `schema_version == 4`, non-empty `queue_point_id`, `queue_point_label` string (l.557-564).
6. `[C]` `_matchablePending` (fail-open **except one new gate**): **while mood sensing is starting or running but no first mood exists yet (`(_moodStarting || _moodService != null) && _currentMood == null`), the list is empty** — requests stay hidden so they do not appear and then vanish. If sensing never starts (microphone not allowed, error, motorcycle) the service is null, so the list is not held back, but an unknown driver mood now matches only "Any". Otherwise keep a request if `MoodPreferenceSet.fromWire(mood_preference).accepts(_currentMood?.name)` AND `VehicleMatch.isAcceptable(vehicle_preference, _vehicleKind)`. Empty/absent preference or all three moods ("Any") ⇒ shown; a specific set needs a known driver mood inside it (unknown driver mood ⇒ hidden; policy of 2026-11-30); "noPreference" vehicle, or an unknown vehicle kind ⇒ shown.
7. `[C]` List (`_PendingList`): keep requests whose pickup is within **30 m of the remaining route ahead of the driver** (`isRouteAligned` over `RouteGeometry.distanceAheadOnPolylineMeters`; a pickup the driver has already passed is excluded); sort oldest-first by `created_at`, tie `id` (`RideQueue.oldestFirst`, ride_match.dart:84); queue position computed **per `queue_point_id`** (`positionsByPoint`). Card state: `unavailable` if no seats (`_remainingCapacity<=0`), `waitingTurn` if position ≠ 1, `tooFar` if driver is **>100 m** from pickup (`canAcceptInboundPickup`), else `acceptable`. Accept enabled only for `acceptable`. The card's auto-accept subtitle reads "Within 30 m of your route".
8. `[U]` Tap Accept → `_acceptRequest` l.677.
   **or** `[U]` toggle "Auto-accept nearby requests" (enabled only while `_acceptingRequests` = (available ∨ driving) ∧ seats>0; l.594,1467). `_tryAutoAccept` runs on every pending snapshot, GPS fix and toggle: needs `_autoAccept`, `_acceptingRequests`, not already accepting, GPS fix; filters `_matchablePending` by route alignment (30 m ahead), keeps position == 1 in its queue AND driver ≤ **100 m** from pickup, and picks the **nearest** one to the driver (queue age only breaks ties).
   **Pause new requests:** `_acceptingRequests` = (available ∨ driving) ∧ seats>0 ∧ ¬`_pausedMidTrip`. With ≥1 passenger already accepted, the Available switch no longer goes offline: `_toggleAvailable(false)` only sets `accepting_requests:false` on the availability doc (`setAcceptingRequests`), turns auto-accept off, hides the pending list and map markers, and shows the toast "No new requests until you switch back on.". It survives reopening the screen, and the server honours it (`evaluateMatch` → `not-available` "Driver has paused new requests."; push alerts also stop).
9. `[C]→[S]` `RideMatchingService.acceptRequest(requestId)` (`ride_matching_service.dart`) → callable `matchRide` (`match-ride.ts:68`):
   - `[S]` unauthenticated → `unauthenticated`. Profile must be `role=='driver' ∧ approved ∧ (status undefined ∨ approved)` l.84-92 else `permission-denied`.
   - request missing → `not-found` l.104. If already `accepted/picked_up` and mine → idempotent success; someone else's → `aborted` l.108-116.
   - no availability doc → `failed-precondition` "Set yourself to Available first." l.118.
   - reads pending queue for same `direction` + `queue_point_id` l.129-143.
   - `evaluateMatch` (`match-ride-eligibility.ts:135-255`), first failing rule wins, in this order: `not-pending`; `own-request`; `legacy-request` (not schema 4 / no queue point); `bad-data` (direction/pickup/driver location); `not-available` (availability.status≠'available', or `accepting_requests === false`); `direction-mismatch` (availability.direction≠request.direction); `wrong-side-of-fence` (`classifyDirection(driver.current_location)`≠direction — inside the Bunzel Building polygon = outbound); `no-capacity` (`remaining_capacity<=0`); `too-far` (haversine driver↔pickup **> 100 m inbound / > 400 m outbound**); `mood-mismatch` (accepted set non-empty, size <3, and the driver `moodTag` unknown or not in the set; policy of 2026-11-30); `vehicle-mismatch` (specific preference, driver kind known and different); `not-first-in-queue` (oldest pending at that point ≠ this request); `destination-required` (outbound with no `driverDestination`).
   - error mapping l.154-162: `not-pending`/`not-first-in-queue` → `aborted`; everything else → `failed-precondition`.
   - transaction l.164-193: re-checks status pending and remaining>0; updates request `status:'accepted', driver_uid, accepted_at, updated_at, driver_profile{name,rating_average,rating_count}, rider_profile{…}, driver_vehicle{type,plate_number}` (+ `driver_destination` if outbound); updates availability `remaining_capacity - 1`.
   - best-effort FCM to passenger `ride_accepted` (notifyPassengerRideAccepted, notifications.ts:415) — failure swallowed l.201-205.
   - returns `remainingCapacity`.
10. `[C]` Success: `_remainingCapacity` set, toast "Request accepted/Auto accepted. N seat(s) remaining." l.684-688. Failure: toast "Failed to accept: <server message>"; request stays pending (l.689-691).
11. `[C]` `_assignedSub` l.1224-1286 (query `requests where driver_uid==me`, keep direction `inbound` & status `accepted`/`picked_up`) fills `_accepted`, draws green pickup markers; `_rebuildRouteForAccepted` l.1153-1222 reorders pickups by nearest index on base polyline, routes `origin → pickups → Bunzel` via `getRouteThroughStops`; toast "Route updated for N passenger pickup(s)." Failure ⇒ alert "Request accepted, but the route could not be updated".
12. `[C]` Seats shown from availability `remaining_capacity` (listener l.223).
13. Server push to drivers (not part of matching): `notifyAvailableDrivers` (on request create), `…OnRerequest`, `notifyDriverWhenEligible` (on availability write when location/tracking/remaining changes) — each calls `evaluateMatch` **and** `isRequestAlongRoute` (`notification-route.ts`) and sends `ride_request_available` at most once per request+`created_at` (marker `driver_notification_states/{driverUid}/requests/{requestId}`). Rule now = full `evaluateMatch` (so ≤100 m inbound / ≤400 m outbound, same direction/side, seat free, not paused, first in queue, mood/vehicle compatible) **plus** the request's point must lie within **30 m of the driver's published `notification_route`, not behind its start**, and the driver must not have `mood_pending`. A driver whose app has not published a route gets no alert (the server never claims route compatibility it cannot verify). A pending passenger leaving the queue re-checks it and promotes the next. **No 60–100 m window and no ETA test exists** (see conflicts).

Loops/Retries: GPS fix loop (5 s/10 m); pending list re-evaluated on every snapshot; auto-accept retry on every GPS fix; route retried until a base route exists.
Data read: `requests`, `driver_availability/{me}`, `ride_points`. Written: `driver_availability/{me}` (create/update/delete), `matchRide` writes `requests/{id}` + availability.

---

## 5. Driver Inbound — the trip

**Entry:** same screen after ≥1 accepted. **Exits:** Complete Ride → `RideCompletionScreen` → Home (l.856-874); Terminate Trip → Home (l.757); early drop-off last passenger → completion screen (l.940-954); cancel passenger (stay).

1. `[U]` "Confirm" on a passenger row (`PickupChecklist` pickup_checklist.dart:147) → `_confirmPickup` driver_inbound.dart:694. Guard: not already confirming and request status in `_accepted` is `accepted` (l.695-698). **No distance/proximity check on confirm.**
2. `[C]` If not yet driving → `_startDriving` l.1102: needs ≥1 accepted, GPS fix; `_tripId ??= newTripId()` (new `rides` doc id); `ensureActiveTripAvailability` (re-creates availability doc unless schema 4 + same direction/capacity + vehicle_kind present, driver_availability_service.dart:86-134); `startTracking` writes `tracking_active:true, tracking_started_at, trip_id, current_location` (l.140-150); GPS interval 5 s/10 m; toast "Trip started. Live driver location sharing is active."; `_refreshDrivingRoute(force)`. Failure → toast "Could not start live tracking"; pickup not confirmed.
3. `[C]→[S]` `requests/{id}.update{status:'picked_up', picked_up_at, updated_at}` (l.702-706). Rule `firestore.rules:575-579`: approved driver, `driver_uid==me`, `accepted→picked_up`, only those keys. `[S]` `notifyRideStatusChange` pushes passenger "You have been picked up" (notifications.ts:455).
4. `[C]` Live tracking for passengers: passenger reads `driver_availability/{driverUid}` (rule `assignedPassenger`, firestore.rules:309-315, only while own request is `accepted`/`picked_up`).
5. `[C]` Rerouting (`_refreshDrivingRoute` l.381-443, called on every GPS fix l.303-304 and forced on assigned-set change l.1280): skip unless `elapsed ≥ 15 s` AND (`distance from displayed route ≥ 75 m` OR `moved ≥ 50 m` since last route). Route = `origin → remaining unpicked pickups (ordered by base polyline) → Bunzel`. Failure keeps last route.
6. `[C]` Pooling while driving: `_acceptingRequests` stays true while `_driving ∧ remaining>0`, so Flow 4 steps 5-11 keep running mid-trip (l.594; auto-accept l.632).
7. Early drop-off (passenger initiated, Flow 10): `[S]` `notifyDriverEarlyDropOffRequest` push (notifications.ts:575). Row shows "Confirm early drop-off" only when `pickedUp ∧ early_dropoff_requested` and button is enabled only while `driving` (pickup_checklist.dart:226-241). `[U]` tap → `_confirmEarlyDropOff` l.887: needs GPS fix, trip id; `wasLastPassenger` captured **before** the write (l.903); `[C]` `recordEarlyDropOff` (ride_completion_service.dart:124-192): requires `status=='picked_up' ∧ early_dropoff_requested==true`; batch: update request `status:'completed', original_destination, destination{id:'early_dropoff',label:'Early drop-off', driver's current lat/lng}, early_dropoff_*`; create `rides/{tripId}_{requestId}` (schema 2, `early_dropoff:true`); archive request chat messages (≤100) into `rides/{…}/messages` with `expires_at = now+15d+1min`. Rule `firestore.rules:581-602`. If last passenger: `goOffline`, stop GPS/mood, `claimRideTokens(tripId)` (Flow 13), push `RideCompletionScreen(earlyDropOff:true)`, then Home. Else toast; tokens claimed later.
8. Cancel an accepted (not yet picked-up) passenger: `[U]` "Cancel trip" under row → dialog (`showDriverTripEndDialog`) with reason ∈ {`driver_unavailable`,`vehicle_issue`,`safety_concern`,`medical_emergency`,`other`} (+note ≤280, required when `other`) → `[S]` callable `cancelAcceptedRide` (driver-trip-lifecycle.ts:146): approved driver only; transaction requires request `driver_uid==me ∧ status=='accepted'` else `failed-precondition`; sets `status:'cancelled', cancelled_by:'driver', cancellation_reason, note`; availability `remaining_capacity + 1` (error if inconsistent: `remaining>=capacity`); then archives to `rides/cancelled_{requestId}_{createdAtMillis}` (failure only logged). `[S]` push to passenger "Driver cancelled the ride" (notifications.ts:490). Driver stays available (availability doc is not deleted).
9. Terminate trip (whole trip): `[U]` "Terminate Trip" (shown only `_driving`) → dialog → `_terminateTrip` l.739 → `[S]` `terminateActiveTrip` (driver-trip-lifecycle.ts:198). Allowed for an approved driver, **or** a suspended driver who still has a `picked_up` passenger (l.127-144). Needs ≥1 active (`accepted`/`picked_up`) request else `failed-precondition`; needs ≥1 `picked_up` else `failed-precondition` "Confirm pickup before terminating a trip." Transaction: `accepted` → `cancelled` (driver); `picked_up` → `terminated_early` + `rides/{tripId}_{id}` doc with `status:'terminated_early'`; **deletes `driver_availability/{me}`**. Chat archived after commit. `[C]` stops GPS + mood, goes Home. **No `calculateRideTokens` call on this path**, and `calculateRideTokens` rejects any trip containing a non-`completed` ride (calculate-ride-tokens.ts:311-316) ⇒ no tokens (including for passengers dropped earlier on the same trip: UNCLEAR whether that is intended).
10. Complete Ride (inbound only): button enabled only when `_completionBlocker()==null` (l.770-784): driving; ≥1 accepted; every accepted `picked_up`; and driver `isInsideUsctc` **or** ≤150 m from Bunzel (GPS null ⇒ passes). Banner shows the blocker text.
11. `[C]` `_completeRide` l.822: re-checks all `picked_up`; `completeRide` (ride_completion_service.dart:284-314): one batch, for each passenger update request `status:'completed', completed_at, profiles` + create `rides/{tripId}_{requestId}` + archive chat. Rule `firestore.rules:580-583,683-690`.
12. `[C]` Then `claimRideTokens(tripId)` (async), `goOffline`, stop GPS/mood, clear state, push `RideCompletionScreen` (driver, shared distance filled in when claim resolves), then `_goHome()` (re-classifies direction next time).
13. Leaving screen: back is blocked while `_driving` or `_accepted` non-empty (alert "Finish the current passenger trip before leaving this screen.", l.334-338); otherwise `goOffline` if available then pop.
14. Emergency button visible while driving: Flow "outside the 15 flows" → `reportPanic`.

Failure paths: pickup confirm failure ⇒ toast "Confirm failed"; complete failure ⇒ toast "Complete failed: …" (trip not completed); `recordEarlyDropOff` failure ⇒ toast.
Data written: `requests/{id}`, `rides/{tripId}_{id}`, `rides/{…}/messages/*`, `driver_availability/{me}`, `reward_ledger/{tripId}_{driverUid}` (server).

---

## 6. Driver Outbound — going available and accepting requests

**Entry:** `DriverOutbound` `driver_outbound.dart` `initState` l.133-142. **Exits:** accepted → Flow 7 (same screen); `_switchToInbound` l.354; `_leaveScreen` l.346.

1. `[C]` Listeners: ride points (active ∧ `supportsOutboundDropoff`) l.156, availability l.167, pending l.447, assigned l.469 (+ **5 s server re-read** l.481, 5 s timeout l.494), GPS l.256.
2. `[C]` Auto-switch: `!_driving ∧ _accepted.isEmpty ∧ states ready ∧ !isInsideUsctc(here)` (the driver left the Bunzel Building polygon) → `_switchToInbound` (after `goOffline` if available) l.271-277,354-376. Disabled once any passenger is accepted.
3. `[U]` Destination — editable only while not driving, not available, and no accepted passengers (`_destinationEditable` l.675): 
   - search `DestinationSearchField` (Places via callables `placeAutocomplete`/`placeDetails`, `places.ts:123,183`; locationBias radius ≤ 50 km) → `_setDestination(point,label)` l.684
   - or tap map (`onTap` l.1501; blocked with alert "Finish or leave the current trip…" when available or passengers accepted; label "Dropped pin")
   - or saved-place chip (`SavedPlacesChipRow`); bookmark button saves place to `users/{uid}/saved_places`.
4. `[C]` `_buildRouteOutbound` l.759: `DirectionsService.getRoute(Bunzel → destination)`; failure ⇒ toast and "Retry route" button (l.1633-1651). Camera fits route.
5. `[C]` Approved drop-off markers drawn only if within **30 m** of the route (`_isNearRoute`); pending requests' **destination** markers drawn only when `_available ∧ !_driving` and within 30 m of route.
6. `[U]` Toggle "Available to drop-off requests" — enabled when `_driverHere`, `_selectedDest`, `_routePlan` non-null and no accepted passengers (l.1612-1619; an already-on switch can always be turned off). `_toggleAvailable(true)` l.1010: alerts if GPS/destination missing (l.1013) or route not built (l.1017); `goAvailable(direction:'outbound', capacity, current_location, destination)` l.1026; then publishing + mood (cars only, l.946-953).
7. `[C]` Pending list: `requests where status=='pending' ∧ direction=='outbound'` + schema-4 filters as inbound; `_matchablePending` has the same mood-known gate (empty until the first mood), the same mood filter (an unknown mood matches only Any), and the same vehicle filter (unknown vehicle kind fail-open) as Flow 4 step 6. Mood sensing, lock and the mic notice work as in Flow 4 step 4 (cars only).
8. `[C]` `_OutboundPendingList` l.1868-2034: keep requests whose **destination** is within 30 m of the route (`isRouteAligned`); order oldest-first; queue position per `queue_point_id` (for outbound = destination point id; `RideQueue.pointIdForRequest` ride_match.dart:104-110); card shows pickup label, drop-off label, count by position. Card `acceptState`: `unavailable` if `_remainingCapacity<=0 ∨ _driving`; `waitingTurn` if position ≠ 1; `tooFar` if driver >400 m from the **pickup** (Bunzel, `canAcceptOutboundPickup`); else acceptable.
   - The "request count per drop-off point" UI described in specs is **NOT IMPLEMENTED**: the list is one card per request, with queue position, not a per-point count.
9. `[U]` Accept (manual only). **No auto-accept on outbound** — comment l.1621-1628, no switch in UI.
10. `[C]→[S]` `acceptRequest(requestId, driverDestination)` l.1062-1081 → `matchRide` (same checks as Flow 4 step 9; additionally `destination-required` if the destination is missing; direction `outbound` ⇒ driver `current_location` must classify as inside the Bunzel Building polygon, **400 m** from the request `pickup` (Bunzel); queue = pending requests with same `queue_point_id` = same drop-off point). Request gets `driver_destination`.
11. `[C]` `_applyAssignedRequests` l.502-571 → `_accepted`; `_rebuildRouteForAccepted` l.817-888: `Bunzel → accepted drop-offs (ordered by base-route index) → final destination`; success toast "Route updated for N passenger drop-off(s)."; failure alert.
12. Passengers "grouped by shared drop-off point": **NOT IMPLEMENTED as grouping logic**; FIFO is per drop-off point (`queue_point_id`), accepted passengers sharing a drop-off just share a route stop.
13. Seats: `remaining_capacity` from availability (l.220); `canAccept = remaining>0 ∧ !_driving` (l.1764).
14. Leaving: blocked while driving or passengers accepted; otherwise `goOffline`.

Data: same as Flow 4 with `driver_availability.destination` = chosen destination (restored from it on re-open, l.198-231).

---

## 7. Driver Outbound — the trip

**Entry:** accepted passengers in `DriverOutbound`. **Exits:** last passenger's drop-off or early drop-off → `RideCompletionScreen` → Home (l.1326-1339); Terminate → Home (l.1146).

1. `[U]` Confirm pickup at Bunzel → `_confirmPickup` (same rule as Flow 5 step 1-3). **No proximity check** to Bunzel. **New: before the first confirm, a "Start the trip?" dialog (`_confirmDeparture`) warns that confirming starts the trip and closes it to more passengers (shows open seats); "Not yet" aborts.** First confirm triggers `_startDriving` l.890 (needs accepted, GPS, destination; `ensureActiveTripAvailability`; `startTracking`; `_refreshDrivingRoute(force)`).
2. `[C]` `_refreshDrivingRoute` l.378-445: same throttle (15 s, 75 m off-route or 50 m moved). Route = `origin → (Bunzel if any passenger not yet picked up) → accepted drop-offs → final destination`.
3. `[C]` After driving starts **no new passengers**: pending list hidden `!_driving` l.1711, `canAccept` false l.1764, map pending markers suppressed l.1406.
4. `[U]` "Confirm drop-off" per picked-up passenger: shown when `pickedUp ∧ !earlyDropOffRequested ∧ dropOffInRange ∧ onConfirmDropOff!=null` (pickup_checklist.dart:245-248); `dropOffInRange` = `_isNearDropOff` → `canConfirmOutboundDropOff(distance(driver, passenger destination))` ⇒ **≤ 30 m**, and **hidden when there is no GPS fix or the destination is unreadable** (fail-closed). Enabled only while driving. (Inbound Complete Ride keeps the 150 m / fail-open rule.) The early-drop-off path is the way out when the driver cannot get within 30 m; the first outbound passenger is then paid normally, not the flat token (`applyFirstPassengerRule` in `calculate-ride-tokens.ts`).
5. `[C]` `_confirmDropOff` l.1287: needs trip id; captures `wasLastPassenger` first; `recordDropOff` (ride_completion_service.dart:252-277) requires `status=='picked_up'`; batch: request → `completed`, create `rides/{tripId}_{id}`, archive chat. Not last ⇒ toast "Drop-off confirmed. Ride Tokens … calculated when the ride completes."
6. `[C]` Last passenger ⇒ `goOffline`, stop GPS/mood, `claimRideTokens(tripId)`, push completion screen (destination label = that drop-off), `_goHome()`. **There is no "Complete Ride" button on outbound** (comment l.1808-1810; only Terminate shown l.1811-1820).
7. Early drop-off / cancel passenger / terminate trip: identical to Flow 5 steps 7-9 (`_confirmEarlyDropOff` l.1202, `_cancelAcceptedPassenger` l.1108, `_terminateTrip` l.1128); early drop-off location = driver's current GPS.
8. Emergency button visible while driving (l.1801-1806).

---

## 8. Passenger Menu

**Entry:** Home tab → "Request a ride" `home_tab_content.dart:271` → `PassengerMenu` `passenger_menu.dart` `_resolve` l.55-121. **Exits:** `PassengerOutbound` or `PassengerInbound` (build l.150-156); error screen with Retry.

1. `[C]` Location service on? else `requestService`; `throw 'Location service is off'` l.57-59.
2. `[C]` Permission: denied ⇒ request; not granted/limited ⇒ `throw 'Location permission not granted'` l.61-68.
3. `[C]` `changeSettings(high, 5000, distanceFilter 0)` l.82; `getLocation()` **8 s timeout**, then `_firstStreamedFix` **15 s**; second timeout ⇒ error "Location is taking too long. Check the device GPS, then try again." l.88-101.
4. `[C]→[S]` `TripDirectionService.classify(here)` (5 s timeout; local polygon fallback; same as Flow 3 step 8) l.105.
5. Decision inside the Bunzel Building polygon (`direction==outbound`) → `PassengerOutbound`; outside → `PassengerInbound`. Any thrown error ⇒ `ErrorState(message, onRetry:_resolve)` (loops back to step 1) l.114-120,138-145.
6. `[C]` Active request resume: both ride screens load the passenger's existing request on open (`_bootstrap`) and restore the selected point if it is active (passenger_inbound.dart:683-715, passenger_outbound.dart:761-775); the screens' own "Cancel" lives in `RideRequestStatusCard` (widgets/ride_request_status_card.dart:123-142).

---

## 9. Passenger Inbound — requesting a ride

**Entry:** `PassengerInbound` `passenger_inbound.dart` `initState` l.141-149 (`_bootstrap` l.637). **Exits:** request pending → waiting UI; accepted → Flow 10; auto-switch to `PassengerOutbound` (l.254-259, 474-492).

1. `[C]` `_bootstrap`: location permission (`Location permission is required.`), `getLocation`/first stream fix **12 s timeout** ("Location is taking too long…"); `RidePointService.getActive()` (`ride_points where active==true`) filtered to `supportsInboundPickup`; sort by distance; if no points ⇒ error "No approved inbound pickup points are active. Ask an administrator to add one." l.721-724. Start passenger GPS stream (1 s / 2 m).
2. `[C]` Selectable points = points **within 20 m** of the passenger (plus the already-selected point) — `_selectablePoints`. The map still shows farther points; the callout says how far ("277 m away") with a warning. Pin tap only opens a callout with status `Selected` / `In range` / `Too far` (l.790-809, 813-825); the pin tap never selects. If the list is empty: "No pickup point within 20 m", with "Only points within 20 m are listed.".
3. `[U]` Choose point from the dropdown → `_selectPoint` l.740: if not active request and `>20 m` ⇒ alert "You must be within 20 m of {name} to select it…"; else route preview `getRoute(point → Bunzel)`; failure ⇒ toast (can still request).
4. `[U]` Preferences: vehicle preference (Motorcycle / Car / Any → `motorcycle`/`car`/`noPreference`) and accepted moods (multi-select Loud/Chill/Quiet; none = Any). Mood options are labelled Any / Calm / Lively / Quiet. If vehicle==motorcycle the mood selector is replaced by `MotorcycleMoodNote` and `_effectiveMoodPreference` forces **Any (`[]`)**.
5. `[U]` "Request" button enabled when no active request, not submitting, a point is selected and a location fix exists. `_submitRequest` l.892:
   - no point ⇒ alert.
   - `_currentLocation == null` ⇒ alert "Waiting for your location…".
   - `distance(current, pickup) > 20 m` ⇒ alert "…Move within 20 m before requesting." (`canPassengerRequestPickup`).
6. `[C]→[S]` `RideRequestService.createRequest` (ride_request_service.dart:51-83) → callable `createRideRequest` (create-ride-request.ts:54) with **20 s client timeout**:
   - `[S]` auth required; `readPoint` validates pickup/destination (id ≤128 chars, label ≤200, lat/lng in range); mood list ≤2 entries from {loud,chill,quiet}, de-duplicated, sorted; vehicle ∈ {motorcycle,car,noPreference}.
   - `[S]` **direction = `classifyDirection(riderLocation)`** — now from the passenger's **own GPS** (`riderLocation`, a required field), not the pickup coordinate; `queue_point = pickup` if inbound else `destination`. **Outbound** (rider inside the Bunzel Building polygon): the pickup must be the Bunzel anchor (±5 m) else `failed-precondition` "Outbound rides must start at the USC-TC Bunzel Building pickup point.". **Inbound** (rider outside): `haversine(riderLocation, pickup) ≤ 20 m` else "Move within 20 m of your selected pickup point before requesting.", and the destination must be the Bunzel anchor.
   - `[S]` transaction: profile must exist, `role` passenger/driver or `roles` contains passenger, `approved==true` and status approved/undefined, else `permission-denied`; existing request status `pending`/`accepted`/`picked_up` ⇒ `failed-precondition` "You already have an active ride request." l.95-98.
   - `[S]` writes `requests/{uid}` `{schema_version:4, rider_uid, direction, pickup, destination, queue_point_id, queue_point_label, status:'pending', driver_uid:null, mood_preference, vehicle_preference, created_at, updated_at}` (FIFO position = `created_at`). Clients cannot create requests (`firestore.rules:488`).
   - **The 20 m inbound rule is now enforced server-side**, as are direction and the Bunzel anchor. Still **not** checked: that the pickup/destination is an approved `ride_points` entry (id, label and coordinates are trusted if well-formed).
   - `permission-denied` ⇒ `RideRequestAccessDenied` "Your account is restricted…"; other errors ⇒ alert "Your ride request was not sent, so no driver has it." ; `TimeoutException` ⇒ alert.
7. `[C]` Waiting UI (`_requestStatus=='pending'`): `SearchingIndicator "Looking for a driver"`, escalates text after **2 min** ("Still looking — fewer drivers…") l.1161-1176; Cancel button (RideRequestStatusCard) → `cancelActiveRequest` (client transaction, ride_request_service.dart:109-148): allowed only `pending`/`accepted`; if `accepted`, increments driver `remaining_capacity` (+1, errors if inconsistent); sets `status:'cancelled'`. Rules l.503-508, 526-535. Passenger cannot cancel once `picked_up`.
8. `[C]` Auto-cancel on drifting (client only): on every passenger GPS fix while `status=='pending'`, if the passenger is now inside the Bunzel Building polygon or > 20 m from the request pickup ⇒ `cancelPendingRequest()` + alert "Ride request cancelled because you moved more than 20 m from the pickup point." (or "…because you entered the Bunzel pickup area."). Not enforced server-side; **no timed expiry/auto-cancel of a pending request exists** (nothing in Cloud Functions or client).
9. `[C]` Widen preferences: after 2 min (`_canAdjustPreferences`, timer `Timer(window - elapsed)` l.215-218), `AdjustPreferencesPanel` lets passenger change mood/vehicle → `updatePendingPreferences` (ride_request_service.dart:89-107): transaction requires `status=='pending'`, updates only `mood_preference`, `vehicle_preference`, `updated_at` — `created_at` and queue place unchanged (rule l.512-523: list ≤2, subset of loud/chill/quiet; vehicle in set).
10. `[C]` Selection auto-clear: if no active request and the selected point drifts >20 m, selection cleared + alert "Your previous pickup point is now more than 20 m away. Choose the nearest available pickup point.". Auto-switch to `PassengerOutbound` via `TripValidators.shouldSwitchPassengerDirection` when the passenger enters the Bunzel Building polygon and no request is active or being cancelled (`pushReplacement`).
11. `[S]` Driver match → Flow 4/6 → request `accepted` → passenger push `ride_accepted` "Driver accepted your ride" (match-ride.ts:202); listener `_listenToRequestStatus` (l.324-331) updates UI.

---

## 10. Passenger Inbound — the trip

**Entry:** request `status` becomes `accepted` while `PassengerInbound` is open (or reopened via Home / notification). **Exits:** completion screen → Home (l.417-432, 456-461); driver-ended notice → Home (l.434-454).

1. `[C]` `_listenToAssignedDriver` l.494-552: `LiveTrackingService.watchAssignedDriver` (live_tracking_service.dart:24-127) watches `requests/{uid}`; while `status ∈ {accepted, picked_up}` and `driver_uid` set it listens to `driver_availability/{driverUid}` and emits `LiveDriverLocation`; `permission-denied` (ride ended) ⇒ emits null silently; also re-reads request from server every 5 s.
2. `[C]` Map: driver marker (car/motorcycle by `vehicle_kind`), rotated by bearing when moved ≥5 m; `LiveTrackingStatusCard`; camera zooms to driver on first tracking-active update. Route refreshed by `_refreshPassengerRoute` l.571-635: `driver → (pickup if still accepted) → Bunzel`, throttled ≥50 m and ≥15 s unless forced; failure keeps last route.
3. `[U]` Chat with driver: `RideContactScreen` (Flow list below).
4. `[U]` Emergency button shown for `accepted`/`picked_up` (l.1136-1141).
5. `[S]`→`[C]` Driver confirms pickup → status `picked_up` → push `ride_picked_up`; UI shows "Early drop-off" button for `picked_up` (l.1142-1151).
6. `[U]` Early drop-off: `_requestEarlyDropOff` l.948: location = driver's live coordinate if `trackingActive` else passenger's `getLocation()`; `requestEarlyDropOff` (ride_request_service.dart:150-168): transaction requires `status=='picked_up'` (else error "Early drop-off can only be requested after pickup."); no-op if already requested; writes `early_dropoff_requested:true, early_dropoff_location, early_dropoff_requested_at, updated_at`. Rule l.536-548 (and suspended passengers l.552-569). `[S]` push to driver. Driver confirms (Flow 5 step 7) ⇒ request `completed` with `early_dropoff_confirmed`.
7. `[C]` Driver ends trip: `_applyRequestData` l.343-410. `endedActiveTrip` = previous status active and new status ∈ {completed, cancelled, terminated_early}. `terminated_early`, or `cancelled` with `cancelled_by=='driver'` ⇒ blocking alert "Trip terminated early" / "Driver cancelled the ride" with reason (reason text from `termination_reason` / `cancellation_reason`) then Home (l.399-407, 434-454). Passenger may then request again from Home. Cancelled by `admin_suspension` ⇒ **no** in-screen alert here (only push); UNCLEAR what the screen shows.
8. `[C]` Arrival: status `completed` (active→completed only) ⇒ `_finishedRequest`, push `RideCompletionScreen(role passenger)` once (`_completionShown`), then `_goHome()` l.393-397,417-432. `[S]` push `ride_completed` (notifications.ts:462; "Ride completed early" when `early_dropoff_confirmed`).
9. There is **no client-side check** that the passenger is actually at Bunzel; completion is whatever the driver does.

---

## 11. Passenger Outbound — requesting a ride

**Entry:** `PassengerOutbound` `passenger_outbound.dart` `initState` l.153-161 (`_bootstrap` l.732). **Exits:** waiting → Flow 12; auto-switch to `PassengerInbound` (l.511-531,569-587).

1. `[C]` `_bootstrap`: permission only (`Location permission is required.`); loads `ride_points` active + `supportsOutboundDropoff`; restores selection if an active outbound request exists; error "No approved outbound drop-off points are active. Ask an administrator to add one." if none (l.780-783). Starts GPS stream (1 s/2 m).
2. `[C]` Auto-switch to inbound: via `TripValidators.shouldSwitchPassengerDirection` when the passenger leaves the Bunzel Building polygon and no request is active or being cancelled.
3. `[U]` Choose drop-off: quick-select favourites row (`passenger_saved_places`, `passenger_top_place`) or "Approved Drop-Off Point" field → `DropOffPointPickerScreen` (search list, `drop_off_point_picker_screen.dart`) → `_selectPoint` l.815: route preview `Bunzel → point`.
4. `[U]` Vehicle and mood preference (same rules as inbound; motorcycle ⇒ mood forced to Any).
5. `[U]` "Request Pickup" enabled when point selected ∧ location fix ∧ no active request ∧ not submitting (l.1307-1313). `_submitRequest` l.957: no point ⇒ alert; no fix ⇒ alert; `!isInsideUsctc(current)` ⇒ alert "You are outside the Bunzel Building area. Return inside the Bunzel geofence before requesting an outbound ride.". **The old "within 100 m of Bunzel" distance check is gone**: being inside the polygon is the whole rule.
6. `[C]→[S]` `createRideRequest` with pickup `{id:'usc_tc_bunzel', label:'USC-TC Bunzel Lobby', Bunzel coords}`, destination = chosen point; also sends `riderLocation`; the server derives direction from that GPS point (inside the Bunzel Building polygon ⇒ `outbound`), requires the pickup to be the Bunzel anchor, and uses the **destination id** as `queue_point_id`. Same validations/errors as Flow 9 step 6.
7. `[C]` Waiting UI same as inbound ("Heading to {name}"), cancel button, 2 min escalation, out-of-range auto-cancel: if the passenger leaves the Bunzel Building polygon while `pending` ⇒ cancelled + alert "Ride request cancelled because you left the Bunzel pickup area.".
8. `[C]` After 2 min `AdjustPreferencesPanel` shows (a) mood/vehicle widen and (b) "Try a different drop-off point": `_pickDifferentDropOff` l.239-302 calls `[S]` callable `suggestAlternativeDropOffs` (`suggest-alternative-dropoffs.ts:94`; reads available **outbound** `driver_availability` docs and counts available outbound drivers whose published remaining route passes within 30 m of each approved drop-off point (`isRequestAlongRoute`, the same check as route-aware notifications; updated 2026-11-30, replaces the earlier 1,500 m destination-proximity count), excluding `excludePointId`; read-only). Client sorts by count desc then name; subtitle "N driver(s) heading this way" when count > 0. Failure ⇒ unranked list (try/catch l.255-261). If no other point ⇒ toast "No other approved drop-off point is available right now."
9. `[U]` Pick alternative ⇒ **staged only** (`_stagedDropOffPoint`); applied on "Update preferences" (`_savePreferences` l.308-348): `cancelActiveRequest()` → `_selectPoint(new)` → `_submitRequest()` (all validations re-run) ⇒ new request with new `created_at` (**queue place is lost** for a drop-off change; only mood/vehicle changes keep it, l.330-338). Failure ⇒ alert "Could not change the drop-off point. Your current request remains active."
10. `[S]` Driver accepts ⇒ push `ride_accepted`.

---

## 12. Passenger Outbound — the trip

**Entry:** request `accepted` in `PassengerOutbound`. Same shared logic as Flow 10 (identical methods at the passenger_outbound.dart equivalents: `_listenToAssignedDriver` l.589, `_refreshPassengerRoute` l.666, `_requestEarlyDropOff` l.1014, `_applyRequestData` l.369, `_showCompletionScreen` l.442, `_showDriverEndNotice` l.460).

Differences
1. Route while `accepted`: `driver → Bunzel → drop-off`; while `picked_up`: `driver → drop-off` (l.692-696). Uses request `destination` (authoritative once active, l.651).
2. Pickup confirm happens at Bunzel (driver, Flow 7 step 1).
3. Early drop-off: same transaction (`requestEarlyDropOff`); driver confirms with a "Confirm early drop-off" button; passenger's `destination` is overwritten with `{id:'early_dropoff', driver lat/lng}` (original kept as `original_destination`).
4. Normal drop-off: the **driver** confirms ("Confirm drop-off", enabled within 150 m of that drop-off); request `completed` ⇒ passenger gets `ride_completed` push and completion screen (title "You have arrived", or "Dropped off" for early drop-off — ride_completion_screen.dart:172).
5. Completion screen → Home.

---

## 13. Driver After the Ride

**Entry:** `RideCompletionScreen(role: driver)` `ride_completion_screen.dart` pushed from Flows 5/7. **Exits:** "Done" → pop → `_goHome()`.

1. `[C]` Screen shows route labels, "Calculating your Ride Tokens…" spinner until `tokenClaimFuture` resolves (`_awaitTokenClaim` l.108-127); then `+N.NN Ride Tokens` with text "Pending admin review. Approved tokens count toward your CES points for the semester." If the future fails ⇒ "Ride Tokens could not be calculated right now. An admin can recalculate it from your ride history." (l.336-351 — see conflicts: no admin recalculation action exists).
2. `[C]→[S]` `claimRideTokens(tripId)` (`ride_completion_service.dart:98`) calls callable `calculateRideTokens` with `{tripId}` only (no client-side timeout found; server `timeoutSeconds: 60`, `calculate-ride-tokens.ts:256-258`). Server steps:
   - auth; `tripId` required; profile must be `role=='driver' ∧ approved==true` (note: does not check `status`) l.271-278.
   - idempotent: if `reward_ledger/{tripId}_{driverUid}` exists ⇒ `{alreadyClaimed:true, totalTokens}` l.284-291.
   - read `rides where trip_id == tripId`; empty ⇒ `not-found`; every ride must have `driver_uid==me` (else `permission-denied`) and `status=='completed'` (else `failed-precondition`) l.293-324.
   - split `early_dropoff==true` rides (flat `EARLY_DROP_OFF_TOKENS`, no distance) from regular rides.
   - fuel price from `config/fuel_price` (gasoline or diesel per `users.fuel_type`, default gasoline); required only if there are regular rides, else `failed-precondition` "No fuel price has synced yet…" l.335-351.
   - `measurePassengerLegs` → Google Routes API (secret `ROUTES_API_KEY`), `optimizeWaypointOrder`; each leg rounded to nearest 10 m (`roundDistanceKm`); total distance must be >0 and ≤ `MAX_TRIP_KM = 100` else `failed-precondition` l.355-376.
   - `allocateRideTokens` (`ride-tokens.ts`): fuel cost = price × km / efficiency(category); tokens = cost ÷ 5; first/whole-distance riders split equally; others use ratio formula; early drop-off flat.
   - `applyCaps` with `priorAwardTotals` (non-`dismissed` ledger rows; semester from `config/ces_period`, absent ⇒ only the lifetime cap) — caps **300 per semester / 1,800 lifetime**, excess forfeited, `uncapped_amount/capped/cap_reason` stored l.400-405.
   - writes `reward_ledger/{tripId}_{driverUid}` (`status:'pending_review'`, `breakdown[]`, `amount`, etc.) l.407-444.
3. `[A]` Review in Flow 15 (Token Claims): approve ⇒ `status:'approved'`; dismiss (reason required) ⇒ `'dismissed'` (token_claims_tab.dart:135-188; rule `firestore.rules:755-760`). `[S]` `notifyRideTokenDecision` push (notifications.ts:646).
4. `[C]` Driver sees history in `TokenHistoryScreen` (`token_history_screen.dart`): filters all/pending_review/approved/dismissed; "All-time approved" total.
5. Optional (outside the 15, see list): ride chat window, report problem (Ride Records), emergency button during active ride.

Gaps: a **terminated** trip never claims (Flow 5 step 9). Failed claim shows an error but there is **no retry button** on the screen (UNCLEAR how a driver retries — no UI path found; the callable is idempotent).

---

## 14. Passenger After the Ride

**Entry:** `RideCompletionScreen(role: passenger)`. **Exits:** "Done" / "Skip for now" → pop → `_goHome()`.

1. `[C]` `_loadRide` l.129: `RideHistoryService().mostRecentCompletedRide(role:'passenger')` (spinner while loading).
2. Decision `ride == null ∨ !ride.canBeReported` ⇒ "You can rate this ride later from Ride Records." + Done (l.404-423).
3. Else `RatingInput` "Rate your driver" — submit ⇒ `ReputationService.submitRating` (`reputation_service.dart:99`) writes `ratings/{rideId}_{myUid}` `{schema_version 1, ride_id, reviewer_uid, reviewer_role:'passenger', reviewee_uid, score 1..5, feedback ≤500}`; rule `firestore.rules:356-377,735-737` (ride must be schema 2, status `completed`, I am a participant, reviewee is the other party; **no update/delete**). Then "Thanks for the feedback" + Done.
4. `[U]` "Skip for now" ⇒ pop (can rate later from Ride Records — `ride_history_screen.dart`, same rating path).
5. `[U]` "Report a problem" (`showRideReportDialog` widgets/ride_report_dialog.dart): category ∈ {safety, conduct, vehicle, route, other}, description **10–1000 chars** → `reports/{rideId}_{myUid}` `status:'open'` (rule l.706-715; one report per ride per user).
6. Ride chat for completed rides: participants can send until `completed_at + 1 day` (rules l.255, ride_contact_screen.dart:104-109); messages expire at 15–16 days (**no consumer enforces `expires_at` in code**; a Firestore TTL policy may exist — UNCLEAR, not in `firestore.indexes.json`).

---

## 15. Admin Menu

**Entry:** `HomeScreen._bootstrap` → `AdminDashboard` (`admin_dashboard.dart`). Sign out `_signOut` l.78 (unregisters device token, `signOut`, `/login`).

Dashboard
- `[C]` Badge counts via Firestore aggregate `count()` polled every **60 s** (`admin_pending_counts.dart:73-78`): registrations `status=='pending'`; reports `open` + `under_review`; token claims `pending_review`. A failing stream hides its badge.
- Rows: Registrations, Reports, Token Claims | Ride Logs, Ride Points, Fuel Price, Semester Period (admin_dashboard.dart:132-198). Admin check is `admin()` rule = approved profile with `role` admin (or roles contains admin) and status approved/undefined (`firestore.rules:36-38,19-24`).
- Admin lists are paged: 30 per page (`kAdminPageSize`), "load more" adds 30; ordered by `created_at` desc.

**15.1 Registrations** (`registrations_tab.dart`)
- Filter tabs `pending`/`approved`/`denied`/`suspended` + search; counts via `loadAdminCounts`.
- `[A]` Open submitted documents from Storage (`downloadAndOpen`, l.384) — admin read of `registration_documents/**` per `storage.rules`.
- `[A]` Approve (`_approve` l.369; confirm dialog) / Deny (`_deny` l.339; reason ≥5 chars, shown to applicant) → `_changeStatus` l.186: one batch writes (a) `registration_requests/{id}` status, `review_reason`, `reviewed_by/at`, `{status}_at`; (b) `users/{uid}` merge with name, role, `roles` (driver ⇒ `['driver','passenger']`), vehicle/fuel/capacity/plate/OR/CR, `status`, `approved = (status=='approved')`; (c) `registration_audit/{auto}`. **This is where the `users` doc is created.** Missing applicant uid ⇒ alert "Cannot review".
- `[A]` Edit details (`_editUserDetails` l.279) → batch update request + `users` + audit (`profile_details_updated`).
- `[A]` "Return to Pending" (status approved/denied/suspended → pending) — this is the only "reset access" control; there is **no password-reset or token-reset action** (NOT IMPLEMENTED).
- `[A]` Suspend (`_suspend` l.347; reason ≥5 chars) → `[S]` callable `suspendAccount` (`suspend-account.ts:18`): caller must be approved admin; `reason` 5–500 chars; sets `users.status 'suspended', approved:false`, request status, audit; cancels the user's `pending`/`accepted` requests (`cancelled_by:'admin_suspension'`); `picked_up` legs stay open. Reinstate = **Approve** on a suspended record (writes `approved:true` through `_changeStatus`).
- `[S]` push `notifyRegistrationDecision` on status change.

**15.2 Reports** (`reports_tab.dart`)
- Segments Conduct (`reports`) | Panic Alerts (`panic_events`, read-only list with totals; no resolve action — rules deny client writes to `panic_events`).
- Report statuses `open`, `under_review`, `resolved`, `dismissed`. `_setStatus` l.142: resolve/dismiss require note ≥5 chars (`resolution_note`); writes `status, reviewed_by, reviewed_at, updated_at` (rule allows only those keys). "Flag" as a distinct status/action: **NOT IMPLEMENTED** (nearest is `under_review`).
- Suspend reported user (`_suspendReportedUser` l.238) → same `suspendAccount` callable.
- `[S]` push `notifyReportDecision` only for `resolved`/`dismissed`.

**15.3 Token Claims** (`token_claims_tab.dart`)
- Filters `pending_review`/`approved`/`dismissed`/`all`. Card shows `breakdown` (token_claim_breakdown.dart) and compares the stored award with `RideTokenPolicy.expectedTotalFor` (re-derivation from recorded distances).
- Approve: if the formula does not match ⇒ extra confirm "Approve an Award That Does Not Match?" (l.143-167); Dismiss: reason required (non-empty) (l.126-133). Writes `status, reviewed_by, reviewed_at, updated_at, review_reason?`; rule allows only `pending_review → approved|dismissed`.
- **Recalculate claim: NOT IMPLEMENTED** (no admin action calls `calculateRideTokens` or re-writes `amount`; completion screen text promises it).

**15.4 Ride Logs** (`rides_tab.dart`, `ride_log_filter.dart`): read-only list of `rides` **grouped by trip** (a pooled trip is one entry showing its passenger count and "Trip {tripId}"), with range (Today / Last 7 days / Last 30 days / All time) and direction (All / Inbound / Outbound) filters, counts per trip, token lookup by `trip_id`; shows Completed / Terminated. No matching-internals view (NOT IMPLEMENTED: matching history; only final ride records).

**15.5 Ride Points** (`ride_points_tab.dart`, `ride_point_screen.dart`, `ride_point_service.dart`): add (`kind` pickup/dropoff/both, name ≥3 chars, description, map location), edit, activate/deactivate (`active`), delete. Rules `firestore.rules:317-328,673-680` (schema 1, name ≥3, kind ∈ pickup/dropoff/both, valid coordinate). Passengers only see `active==true`.

**15.6 Fuel Price** (`fuel_price_screen.dart`): shows `config/fuel_price` (price, week, basis `doe_common_price` vs `median_of_retailers`) and `config/fuel_price_status`; "Refresh now" → callable `refreshFuelPrice` (admin-only server check). Scheduled `scheduledFuelPriceRefresh` daily 14:00 Manila (`fuel-price.ts:690`). Failure notifies admins once per newly-broken sync (`fuel_price_sync_failed`).

**15.7 Semester Period** (`ces_period_screen.dart`): writes `config/ces_period` directly (`semester_label`, `semester_start`, `semester_end`); validation: end must be after start (l.103); rule is only `admin()` (shape not validated server-side).

---

## Implemented features outside the 15 flows

- **Ride chat** (`ride_contact_screen.dart`, `ride_contact_service.dart`, `chats_tab_content.dart`, `driver_chats_screen.dart`, `passenger_chats_screen.dart`): live chat in `requests/{id}/messages` (create only while `accepted`/`picked_up`, text 1–500 chars, `ride_created_at` tied to current request `created_at`); after completion `rides/{rideId}/messages` writable for 1 day after `completed_at`; push `chat_message` (notifications.ts:519,547).
- **Emergency / panic button** (`widgets/emergency_feature_placeholder.dart` → callable `reportPanic`, `report-panic.ts:13`): only while the user has an `accepted`/`picked_up` request (passenger first, else driver); writes `panic_events` and pushes every approved admin. Does **not** contact anyone outside the app.
- **Ride reports** (`ride_report_dialog.dart`, `ride_history_screen.dart`) and **ratings/reputation** (`reputation_service.dart`, `reputation_screen.dart`).
- **Ride history** (`ride_history_screen.dart`, `ride_history_service.dart`), **Token history** (`token_history_screen.dart`), **CES certificate** (`ces_certificate_screen.dart`).
- **Saved places** — driver destinations (`saved_places_screen.dart`, `saved_places_service.dart`), passenger favourite drop-offs/top place (`passenger_saved_places_service.dart`, `passenger_top_place_service.dart`), home place (`home_place_service.dart`).
- **Account settings**: change password (`change_password_dialog.dart`, `password_change_service.dart`), vehicle details (`vehicle_details_settings_screen.dart`), replay tutorial (`OnboardingService.replayRequested`), **delete account** → callable `withdrawAccount` (`privacy-retention.ts:81`; blocked while an active ride exists), sign-out.
- **Push notifications**: FCM token claim callable `claimDeviceToken`, triggers in `notifications.ts` (request available, status changes, early drop-off request, chat, registration/report/token decisions, panic, fuel sync failure); tap-to-open routing `notification_navigation_service.dart`.
- **Mood detection** (cars only): `mood_detection_service.dart`, `services/mood/*` (YAMNet + arousal head + rule, 5.3 s windows), mic notice + OS permission, Android foreground service and iOS audio session while sensing (`mood_foreground_service.dart`). Locks on first accepted request (Flow 4 step 4).
- **Ride point suggestions** (new): a passenger can propose a new pickup/drop-off point (`ride_point_request_service.dart`, `ride_point_requests_screen.dart`, `ride_point_requests` rules: create-only as pending, own-read, max 3 pending per user enforced client-side); an admin approves/rejects in the Ride Points tab, and approval creates the `ride_points` doc in the same batch.
- **Driver background location** (`driver_background_location_service.dart`): foreground-service notification on Android / location indicator on iOS, only while a driver is Available or on a trip; never for passengers.
- **7-day idle session** (`session_service.dart`): local last-active time; past 7 days idle the user is signed out.
- **Onboarding**: welcome carousel, Home tour, `OnboardingHint` cards.
- **Data retention**: `purgeExpiredPersonalData` (scheduled, `privacy-retention.ts:118`), `expireRideParticipantDetails` (on ride create, l.162).
- **Network banner** (`connectivity_plus`), **Crashlytics** (main.dart).
- **Directions/places proxies**: `computeRouteAsia` (`compute-route.ts:44`), `placeAutocomplete`, `placeDetails`.
- **Navigation hand-off** to Google Maps (`maps_navigation_service.dart`, navigation button on driver screens).
- **Account status guard**, **PendingScreen**, **denied-registration resubmission**.
- **Firebase App Check** activation (`app_integrity_service.dart`, main.dart:41-44) — see conflicts.

## Code-vs-comment conflicts and documentation mismatches found

1. **Notification window / ETA rule is not implemented as worded anywhere.** The old UI text (300–400 m, ETA > 3 min) and, in the last commits, the 60–100 m wording were removed from the driver idle message. `kInboundPickupNotificationMinimum/MaximumMeters` (60/100 m) and `isInNotificationWindow` still exist in ride_match.dart with **no caller**, and no ETA test exists. Actual push rule: `evaluateMatch` (inbound ≤100 m, outbound ≤400 m, same direction/side, seat free, not paused, first in queue, mood/vehicle compatible) **and** the request point within 30 m of the driver's published remaining route (`notification-route.ts`). Capacity condition is `remaining_capacity > 0`, not "passengers on board below capacity". The manuscript's "100 m, no minimum" matches the inbound acceptance distance, not a separate window.
2. **Auto-accept subtitle** now reads "Within 30 m of your route" and matches the conditions (pickup ≤30 m from the remaining route AND driver ≤100 m from the pickup AND first in its queue). Resolved.
3. **"nothing filters on moodTag yet"** comments (driver_inbound.dart:1803-1804, driver_outbound.dart:2000-2001) are stale: `_matchablePending` and `evaluateMatch` both filter on it (an unknown driver mood matches only Any since 2026-11-30).
4. **Pickup confirmation has no distance gate** on either direction (only the drop-off confirm and inbound Complete are distance-gated).
5. **`createRideRequest` still trusts the submitted pickup/destination id, label and coordinates** (does not verify they match an approved `ride_points` doc). It does now enforce direction (from `riderLocation`), the Bunzel anchor and the 20 m inbound distance.
6. **Passenger request has no expiry/auto-cancel by time**; the only auto-cancel is the client-side drift check (inbound: >20 m or entering the Bunzel polygon; outbound: leaving it) while the app is running. The 20 m rule is enforced at creation only, not continuously, on the server.
7. **No admin "recalculate token claim"** despite completion-screen copy (ride_completion_screen.dart:347-350) and a comment (token_claims_tab.dart:268).
8. **App Check is wired in code** (`AppIntegrityService.activate()` in main.dart:41-44, debug provider in debug builds, Play Integrity/DeviceCheck otherwise) while the project notes say it is scoped out. Whether the backend *enforces* it is not visible in the repo — UNCLEAR.
9. **Outbound "group by drop-off point / count per point"** is not implemented as a UI feature; queues are per drop-off point and each request is its own card.
10. **Driver Menu seat choice is discarded** when an active request exists (driver_menu.dart:205-206 uses `_maxCapacity`, not `_seats`).
11. **Terminated trip pays nothing, even legs already completed earlier on the same trip** (no claim is triggered and `calculateRideTokens` refuses trips with non-completed rides).
12. **Chat `expires_at`** is written but no code consumes it (matches earlier project note); TTL policy presence is UNCLEAR from the repo.
13. **`Duration`/timeouts** are inconsistent by screen: Driver Menu GPS 20 s + 15 s; Passenger Menu 8 s + 15 s; Passenger Inbound 12 s; Driver route/destination GPS 8 s.

## Not found (searched, not in code)
- Realtime Database / any RTDB rules.
- Payment, wallet, fare logic (none).
- Time-based expiry of pending ride requests.
- Admin password-reset / token-reset action; admin token recalculation; "flag" report status.
- Driver-side proximity requirement for confirming a pickup (still none; only drop-off confirm is distance-gated, 30 m outbound).
- Auto-accept for outbound.
- Server-side re-check of the passenger's distance after the request is created (only the creation-time check exists).
