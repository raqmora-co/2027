# HANDOFF
Read `PROJECT_PROGRESS.md` (bottom sections) first. Free services only; no deployment, no real Supabase, no migrations on a real database.

## State
- Content Parts 1-2 complete; migrations 0001-0009 verified locally. `0010_speed_variety.sql` exists but its origin is undocumented and its test fails.
- Local tools: Postgres 16 on port 5433 (`scripts/sql`), PostgREST binary (`/tmp/br/postgrest`, re-download v12.2.3 if missing), `scripts/e2e/*.sh`.
- Audit findings and the proposed order of work: last section of `PROJECT_PROGRESS.md`.

## Next
1. Resolve: `test-points.mjs:52` and the 0010 wrong-answer test. Record who changed what.
2. Then follow parts B to H of the proposed order, updating this file after each.
