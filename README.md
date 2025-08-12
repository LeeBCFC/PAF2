
# Party-All-Night Flight Finder — MAN & BHX Starter (Next.js)

A minimal Next.js API + UI to search **evening outbound → dawn return** flights for **Manchester (MAN)** and **Birmingham (BHX)** using Duffel's Flights API.

## Quick start
1. `npm i`
2. Copy `.env.example` to `.env.local` and set `DUFFEL_TOKEN`.
3. `npm run dev` and open http://localhost:3000

## API
`GET /api/search-night-trips?origin=MAN&dest=AMS&date=2025-09-12&nonstop=1`

- Outbound window (local at origin): `outFrom` `outTo` (default 16:00–22:30)
- Return window (local at destination, next day): `retFrom` `retTo` (default 04:00–08:30)
- `nonstop=1` (default) or `0`

## Files
- `/pages/api/search-night-trips.ts` — calls Duffel Offer Requests and filters for the party-all-night logic.
- `/lib/airports.json` — IATA → IANA timezone + transfer mins.
- `/components/OfferCard.tsx` — simple result card with **Usable party hours**.
- `/pages/index.tsx` — basic form.

## Notes
- If no `DUFFEL_TOKEN` is set, the API returns **mock offers** so you can test the UI.
- You can extend `/lib/airports.json` with more cities at any time.


## Anywhere mode
- Add `anywhere=1` instead of `dest=IATA`:
  - `GET /api/search-night-trips?origin=MAN&date=2025-09-12&nonstop=1&anywhere=1`
- Destinations are loaded from `/lib/destinations.json` buckets (`from_MAN`, `from_BHX`).
- Results are combined, filtered for party‑all‑night rules, and sorted by **usable party hours** then **price**.
