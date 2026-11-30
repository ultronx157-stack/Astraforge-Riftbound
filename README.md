# Astraforge: Riftbound

A single-player browser game. The project runs from static HTML, CSS and JavaScript in `dist/`. No package install, build step, environment variables, or API keys are required to play locally.

## Run locally

From the repository root, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory dist
```

Open http://127.0.0.1:8000/ for the Arena, then use the navigation for Relic Vault, Training, and Save Transfer. Saves are stored per browser origin; use Save Transfer to move progress between origins.

## Deploy to staging

Use an authenticated Vercel CLI account with access to the existing `team-7-370d / astraforge-riftbound` project:

```sh
vercel link --scope team-7-370d --project astraforge-riftbound
vercel deploy --scope team-7-370d --target=staging
```

Production publishing remains a separate approval step. See `dist/assets-and-licenses.txt` for the asset inventory and `dist/release-progress.json` for checklist evidence.

## Source provenance

Imported from the READY staging source deployment `dpl_CU8L5KmxJhCwGSus6g7vmYTN85ia` on 2026-11-30. Source files were read back from Vercel and committed to this repository; the import does not change any Vercel deployment or production alias.
