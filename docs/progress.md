# Progress log

Newest entry at the top. Updated at the end of each Claude Code session.

## 2026-12-03 — Initial state snapshot

**Branch:** main @ b3551df (last commit 2026-08-30)

### What this is
Marine Data Worker: a standalone Node service that processes queued DareToFish launch-site bathymetry/contour jobs (source data, clipping, hillshade and contours, PMTiles, upload to Cloudflare R2, results written to Supabase). Independent of the DareToFish app.

### Current state
- Node >= 20, TypeScript (src/), Dockerfile, many npm scripts (worker, worker:once, worker:drain, worker:queue, worker:requeue-generated, worker:cleanup-cache, worker:clear-r2-tiles, structures:import, build).
- Key deps: aws-sdk S3 client, supabase-js, dotenv. supabase/ dir present with no migrations.
- No vercel.json or wrangler; no .github/workflows (Dependabot config only).
- Architecture writeup lives in the DareToFish repo at docs/marine-data-worker.md.

### Recent work (from git log)
- Dependabot tracking for npm, docker and actions (then fixed to drop the missing actions ecosystem).
- Lower default MIN_ZOOM to 2; added worker:clear-r2-tiles.
- Cache volume moved to a NAS bind mount with retention cleanup.
- Land-artifact fixes with a coastline mask; hard land cutoff at -1m.
- Contours and hillshade generated once per fixed grid cell, not per site.
- Global OSM marine structure import and worker:check-force-run.

### Decisions
- Progress log added as part of personal Claude Code setup; one entry per session, newest first.

### Open issues / next steps
- None recorded yet.
