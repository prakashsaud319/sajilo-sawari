# Sajilo Sawari — Architecture

Auto-rickshaw ride-hailing for short intra-city trips in Mahendranagar and
Dhangadhi, Kanchanpur/Kailali, Nepal. Landmark-to-landmark booking, fixed
transparent fares plus offer-your-fare, cash-first, Nepali-first UI.

## Stack

- **Client**: single-page web app (installable PWA target; Play Store via
  Trusted Web Activity once the closed test passes).
- **Backend (Sprint 2)**: hosted app server + relational database. Real
  accounts, sessions, trips, offers, messages, ratings and an earnings
  ledger — no more single-browser simulation.
- **Maps**: OpenStreetMap tiles (Leaflet), static-map fallback when tiles
  are unreachable.
- **Planned integrations (Sprint 3)**: SMS OTP gateway (Nepal), eSewa /
  Khalti merchant payments, push notifications.

## Data model

- `accounts` — phone-number identity, role (passenger / driver / admin),
  profile, language, city.
- `otp_codes` — 6-digit login codes with expiry. In the closed-test build
  the code is shown on screen, clearly labelled, until an SMS gateway is
  connected.
- `sessions` — login sessions per account.
- `driver_profiles` — onboarding application + four-document verification
  checklist (driving licence, blue book, insurance, photo ID). A driver can
  only go online after all four documents are verified and an admin
  approves.
- `trips` — one shared record per booking: passenger, driver, city,
  pickup/drop landmarks, distance, fare mode (fixed / offer), fare,
  platform fee (10%), driver net, payment method/status, trip code,
  status lifecycle (requested → accepted → arrived → started → completed /
  cancelled / no-show), cancel reason, rating.
- `offers` — passenger offer + driver counters for offer-your-fare trips.
- `messages` — in-trip chat between passenger and driver.
- `saved_places` — editable Home/Work per account.

## Fare engine

- Base Rs 40 + Rs 18/km, minimum fare Rs 60, rounded to the nearest Rs 5.
- Shared seat ≈ 60% of solo fare.
- Promo `SAJILO10` = 10% off fixed fares.
- Platform commission 10%; driver sees gross, fee and net before accepting.
- Passenger no-show fee Rs 30.

## Safety

- 4-digit trip code: driver must enter the passenger's code to start.
- Verified driver identity (documents + admin approval).
- Share-trip, SOS numbers (100 police, 103 traffic, 102 ambulance).
- Call links and in-trip chat; no personal numbers exposed in listings.

## Cities and landmarks

- Mahendranagar: 13 landmarks. Dhangadhi: 11 landmarks.
- Landmark search + GPS "Near me" for pickup.
- English / नेपाली full UI toggle.

## Launch path

1. Sprint 2 closed test (this build) with 15–20 testers.
2. Google Play: new personal developer accounts must run a closed test
   with ≥12 testers opted in for 14 continuous days before production
   access; review after that.
3. Sprint 3: SMS OTP, eSewa/Khalti, push, driver payouts.
