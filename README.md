# Firefly: lucky draw, photo wall and voting for live events

> **Source code is private** (company work at [Creo.Farm](https://creo.farm)).

Firefly runs the on-stage parts of corporate and community events: a projector lucky draw, a guest photo wall with moderation, and live voting. Organisers manage everything from a phone or laptop.

**My role:** founding software engineer and sole developer.

## Results (production data)

| | |
|---|---|
| Client events | **11**, including HDB Family Fiesta 2026, Aramco Dinner & Dance, Hot Palette Dinner & Dance and Hypergrowth Summit 2026 |
| Participants | about **1,950** |
| HDB Family Fiesta 2026 | **1,125** attendees, **292** guest photos |
| Guest photos overall | **350+** |

## Engineering highlights

- **Server-authoritative draws.** Winners are decided once on the server and shared by every signed-in device (stage, projector, staff phones). Re-rolls, batch draws of 1–50 winners and an atomic Continue survive refreshes and flaky venue Wi-Fi.
- **Weighted draws** by attendee points, CSV or paste import, and a duplicate-attendee review that pauses draws until resolved.
- **Photo wall** with private R2 storage, header-only image validation, upload limits per event, moderation and fixed retention.
- **Rehearsal scripts** simulate several devices acting at once against a local stack, including a failure of the attendance feed.

**Stack:** React · TypeScript · Vite · Cloudflare Workers and R2 · Supabase (Postgres, Auth) · Vitest
