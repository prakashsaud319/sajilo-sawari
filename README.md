# Sajilo Sawari — सजिलो सवारी

Built by **Prakash Saud** — B.Arch. student at Far-Western University, Mahendranagar, Nepal. Portfolio: https://www.saudprakash.com.np · LinkedIn: https://www.linkedin.com/in/prakashsaud

**The auto rickshaw booking platform for Mahendranagar & Dhangadhi.**

In Kanchanpur and Kailali there are no taxis — the auto rickshaw *is* the taxi. Thousands of autos run in Mahendranagar and Dhangadhi, yet there is no valid platform connecting them with passengers. People wait and walk; drivers circle empty. Sajilo Sawari fixes the matching: book an auto for a short city trip in a few taps, see a fixed fare before you ride, and watch your auto come to you on a live map.

## The problem

- **Passengers** wait at chowks and bazaars with no idea when an auto will come, then haggle over the fare.
- **Auto owners/drivers** burn fuel circling for customers instead of being matched to the nearest waiting passenger.
- **The cities** have thousands of autos and zero digital infrastructure for them.

## The product

- **Landmark-to-landmark booking** — pickups the way people actually speak: "bus park gate", "hospital", "campus chowk", "bazaar"
- **Short intra-city trips** — 1–6 km hops across Mahendranagar and Dhangadhi
- **Fixed transparent fares** — zone + distance pricing shown before booking; no haggling
- **Shared-seat option** — per-seat pricing for shared rides, full-auto price for private
- **Live map** — see nearby autos, your assigned driver, and your trip in real time
- **Driver mode** — go online, accept nearby requests, earnings dashboard, demand heat zones
- **Cash-first payments** — pay the driver in cash; eSewa/Khalti integration in a later sprint
- **Nepali-first UI** with English toggle; light enough for budget Android phones
- **Safety** — driver photo + plate before pickup, share-trip, SOS

## Sprint board

Working in public, sprint by sprint. Each sprint ships to this repo.

- [x] **Sprint 1 — Product prototype** ✅: interactive passenger + driver flows, live map of both cities, fare engine, booking lifecycle — shipped as `index.html` (open it in any browser)
- [x] **Sprint 2 — Real app core**: production web app (PWA), phone-OTP login design, backend API + database, driver onboarding & verification, admin panel
- [x] **Sprint 3 — Complete & harden**: eSewa/Khalti payments, SMS notifications, ratings & reviews, demand heatmap for drivers
- [ ] **Sprint 4 — Launch prep**: Android packaging for Google Play (TWA), store listing, Mahendranagar pilot plan (first 20 drivers), pricing validation

## Tech direction

- Progressive Web App (installable, works on low-end Android) wrapped for Google Play via Trusted Web Activity
- Live maps on OpenStreetMap
- Backend API + relational database (trips, drivers, passengers, fares, ratings)

## Founder

**Prakash Saud** — B.Arch. student, Far Western University, Mahendranagar, Nepal. Built for the cities he lives and studies in.
Portfolio: https://prakash-saud-portfolio.vercel.app/

## Status

🚧 In active development — Sprint 2 production core shipped (10 Dec 2026) — real accounts, database, driver onboarding, admin. Sprint 1.3 shipped (10 Dec 2026): passenger and driver sides linked into one marketplace (shared trip, trip-code start, failure states, driver net earnings). Sprint 3 shipped (10 Dec 2026): notification feed, reference-based eSewa/Khalti test checkout, security hardening, transparency section, offline handling. Launch (Play account + merchant accounts + SMS gateway) when ready.
