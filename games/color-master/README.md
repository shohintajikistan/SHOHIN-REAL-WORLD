# COLOR MASTER — Paint Sort

COLOR MASTER is an offline-first paint-sorting puzzle being developed inside SHOHIN-REAL-WORLD.

## Current playable build

Open `index.html` in a modern browser or serve this directory with any static HTTP server. The current build includes:
- responsive, phone-first interface;
- tap-to-pour sorting with four layers per flask;
- level progression with increasing color count;
- undo and restart;
- local progress/coin persistence through `localStorage`;
- no network dependency and no advertising SDK.

## Important status

This is the first playable web implementation, not the finished Android release. The liquid is currently represented by animated color layers; physically simulated fluid, native Android packaging, backend services, AdMob and Google Play release are future milestones. Do not represent the 100,000-concurrent-user target as tested or achieved.

## Planned technical direction

- Keep the single-player puzzle engine deterministic and local-first.
- Version and validate save data; never trust client-side coins or progression for online rewards.
- Keep online identity, leaderboards and matchmaking as separate backend services.
- Add rate limits, authentication, server-side validation, observability and backups before enabling network features.
- Package the stable game for Android after gameplay and device testing.

## Development

No build step or third-party runtime dependency is required for this initial web build.
