# Astraforge: Riftbound

A single-player browser game. The intended project layout is static HTML, CSS and JavaScript in `dist/`. No package install, build step, environment variables, or API keys are required to play locally.

## Run locally

Once the complete source is present, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory dist
```

Open http://127.0.0.1:8000/ for the Arena, then use the navigation for Relic Vault, Training, and Save Transfer.

## Deployment

The existing Vercel project is `team-7-370d / astraforge-riftbound`. Use an authenticated Vercel CLI account to link and deploy to staging. Production publishing is a separate approval step.

## Import status

This repository was initialized on 2026-11-30. The source package is available from the Astraforge Vercel staging deployment `dpl_CU8L5KmxJhCwGSus6g7vmYTN85ia` and the saved source archive. The GitHub connector returned truncated contents for larger source files, so the full application source has **not** been pushed yet. No Vercel deployment or production alias was changed by this repository setup.
