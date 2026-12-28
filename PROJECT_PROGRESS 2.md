# PROJECT_PROGRESS

## Part 1: Foundation (done)
Next.js 15 + TypeScript + Tailwind 3.4 + Supabase clients (unused yet), RTL Arabic layout, game registry/engine contracts, draft SQL schema.

## Part 2: UI design (done)

### Pages (all separate routes)
| Route | Status |
|---|---|
| `/` Home: hero, play/create buttons, join-by-code, popular, new, top players, platform stats | Done. Stats and top players show nothing/empty state until real data exists |
| `/games` Library with tier + difficulty filters (working) | Done |
| `/games/[slug]` Details, how-to, stats, other games | Done |
| `/rooms` Hub, `/rooms/new` Create, `/rooms/join` Join | Done. Join validates the code and navigates; Create is preview only (button disabled) |
| `/rooms/[code]` Lobby | Design only. Copy code/link work; players are **demo data** badged; Start disabled |
| `/profile` | Done. Guest state, stats show "—", empty match list |
| `/leaderboard` | Done with **demo data**, clearly badged and explained |
| `/achievements` | Done. 8 definitions, all shown locked (no user data yet) |
| `/pricing` | Done. Proposed plans, no prices, premium disabled |
| `/settings` | Done. Reduced motion + sound toggles saved in localStorage (working); English disabled |
| `/login` | Done (UI). Fields and submit disabled until Supabase Auth |
| `/more` | Mobile-only entry to profile, achievements, pricing, settings, login |

### Design system / UX
- Tokens in `globals.css`; reusable UI: Button/ButtonLink, Card, Pill/StatusBadge/TierBadge/DemoBadge, Notice, PageHeader, SectionHeader, EmptyState, StatTile, Segmented, Toggle, Field/Input, Icon.
- Game cards: per-game SVG art (`GameArt`), players range, difficulty, free/premium badge, play button ("قريباً" while the game is not live).
- Navigation: desktop header (6 links + settings + login + play); mobile bottom bar with icons (5 items, "المزيد" for the rest).
- Motion: fade-up on every navigation (`app/template.tsx`), hover lifts; respects `prefers-reduced-motion` and the in-app toggle.
- Data model additions: `GameDefinition` gained `difficulty`, `tier`, `isNew`, `featured`, `howTo`. `featured`/`isNew` and which games are free vs premium are editorial assumptions.

### Testing done
- `tsc --noEmit` and `next build`: pass (21 static/dynamic pages).
- Every route returns 200 (unknown game and invalid room code return 404).
- Chromium (Playwright) at 360x740 and 1280x800: no horizontal overflow on any page, no console/page errors.
- Interactions verified: join code (valid and invalid), library filters incl. empty state, create-room game switching and summary, settings toggle persisted after reload, mobile nav active state, copy button present.
- Screenshots reviewed: mobile home, library, lobby.

### Known limits / not done
- Not tested on real phones/Safari; only Chromium. Clipboard copy not verified in browser.
- No game logic, real rooms or payments (Part 4+). Accounts and profile stats are Part 3 (below). Sound setting has no effect yet.
- Room codes: `/rooms/new` and `/rooms/join` are real routes, so Part 3 code generation must never produce `NEW` or `JOIN`.
- Library filter is client-side on the static registry.
- Premium plan has no price by design. `npm audit` advisories still not reviewed.

## Part 3: Accounts & players (code written, NOT yet verified against a live Supabase project)

> **Verification status, read first.** This environment had no network, so `npm install` failed and `next build`, `tsc`, a browser and a Supabase project were all unavailable.
> Verified: 41 assertions on the pure logic (username/email/password rules, open-redirect guard, route matching, level math) pass under Node; a syntax-only TypeScript pass found 0 syntax errors.
> **Not verified:** `npm run typecheck`, `npm run build`, any page rendering, the SQL migration, and the real signup / login / logout / password-reset / avatar flows. Run the checklist under "How to test" before trusting any of it.

### What was added
- **Migration** `supabase/migrations/0002_accounts.sql` (run after 0001): profiles (`username` unique case-insensitive, `avatar_path`, `player_code`, `points`, `wins`, `matches_played`, generated `level` and `win_rate`), trigger that creates a profile on signup, `is_username_available()` and `platform_stats()` RPCs, `achievements` + `user_achievements` (8 seeded), public `avatars` storage bucket (2 MB, jpeg/png/webp, each player writes only inside their own folder).
- **Security model:** email/password/sessions live only in `auth.users`. `profiles` holds public data only. Column privileges let a signed-in player update **only** `username` and `avatar_path`; a BEFORE UPDATE trigger also blocks `points/wins/matches_played/player_code/id/created_at` for API roles. No client insert/delete on profiles; no client write on achievements. RLS on every table. Avatar is stored as a path in the player's own folder (a check constraint rejects arbitrary URLs).
- **Auth flows (real Supabase Auth):** register (username + email + password, live username availability, strength meter), login, logout (POST `/auth/signout`), forgot password (`/forgot-password`, no account enumeration), reset password (`/reset-password`), email confirmation with resend + cooldown, session kept by cookies and refreshed in `src/middleware.ts` (uses `getUser()`, not `getSession()`).
- **Routes:** `/login`, `/register`, `/forgot-password`, `/reset-password`, `/account` (avatar, username, email, password, player code, join date, sign out), `/profile` (own: level + progress, points, rank, matches, wins, win rate, badges), `/players/[username]` (public view, public fields only), `/auth/callback` (PKCE), `/auth/confirm` (token hash), `/auth/signout`.
- **Protection:** `/profile` and `/account` redirect guests to `/login?next=...`; signed-in players are redirected away from login/register/forgot. `next` is validated (no open redirect).
- **Wired to real data:** header user menu (avatar + name), mobile "المزيد" (login/register or account/sign out), leaderboard (real players by points; demo data only when Supabase is not configured), home "top players" and platform stats, achievements page (unlock state for the signed-in player).
- **Misc:** security headers in `next.config.ts`, `Field` got an `error` prop, new `Avatar` and `Alert` components, `.env.example` documents the anon-vs-service-role rule.

### Behaviour notes
- `/achievements`, `/profile`, `/account` are now dynamic (they read the session). Home, leaderboard, public profiles revalidate every 60 s.
- Level formula: level n starts at 100*(n-1)^2 points (L2 = 100, L3 = 400, L4 = 900). It is generated in the database and mirrored in `src/lib/players.ts`; change both together.
- Platform stats show `0` matches until Part 4 records matches. Leaderboard lists players with points > 0 only.
- Nothing can raise points/wins yet: no writer exists by design. Part 4 must add a trusted writer (SECURITY DEFINER function or Edge Function with the service role).
- Session persists via long-lived cookies (no "remember me" toggle).

### How to test (do this once keys are set)
1. `npm install && npm run typecheck && npm run build` (fix anything the type checker finds: it could not be run here).
2. Run 0001 then 0002 in the Supabase SQL editor. Confirm the `avatars` bucket exists.
3. Register with a new email and username; confirm a `profiles` row appears with a `player_code`. Try the same username in a different case: must be refused.
4. With "Confirm email" ON: signup shows the check-your-email screen, the link signs you in, login before confirming shows the resend button. With it OFF: signup signs you in directly.
5. Login, reload (still signed in), close/reopen browser (still signed in), sign out (cookie gone, `/profile` redirects to login).
6. Forgot password: link opens `/reset-password` (same browser), new password works, old one does not.
7. `/account`: change username (duplicate refused), upload and remove an avatar, change password, change email.
8. In the browser console, with a signed-in session, run `await supabase.from("profiles").update({ points: 99999 }).eq("id", "<your id>")`: must fail with a permission error. Also try updating another player's username: must change 0 rows / fail.
9. As a guest, open `/profile` and `/account` (redirect), and `/players/<name>` (works, shows no email).
10. Check mobile (360 px) and desktop layouts of login, register, account, profile.

### Remaining external requirements (cannot be done from code)
1. **Supabase project**: create it, set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` locally and in Vercel (plus `NEXT_PUBLIC_SITE_URL`).
2. **Run both migrations** (0001, then 0002).
3. **Auth > URL Configuration**: Site URL = production domain; Redirect URLs = `http://localhost:3000/**`, the production domain `/**`, and the Vercel preview pattern if used. Without this, confirmation and reset links fail.
4. **Auth > Providers > Email**: decide "Confirm email" (recommended ON for production); set minimum password length to 8 and require letters + digits (matches the UI). Leaked-password protection needs a paid plan.
5. **Custom SMTP for production.** Supabase's built-in mailer is heavily rate-limited and meant for testing only. Use a provider (Resend, Brevo, ...) and a verified sender domain. Update Auth rate limits afterwards.
6. **Email templates (recommended).** The default templates use the PKCE link, which only works if the player opens it in the same browser that requested it. To work from any device, change the templates to: confirm signup `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=signup`, reset `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=recovery`, change email `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=email_change`. Arabic wording of the templates is also yours to write.
7. **Bot protection (recommended):** enable CAPTCHA (Turnstile or hCaptcha) in Auth > Attack Protection; the forms need a small change to send the token once you choose one.
8. **Account deletion is not implemented.** It requires a server-side admin call with the service role key (Edge Function or protected route). Decide the policy first (privacy/legal wording is also yours).
9. `npm audit` advisories are still unreviewed.

### Notes for Part 4 (not started)
- `rooms readable` / `players readable` policies from 0001 let any signed-in user list every room and code. Tighten them when rooms are built.
- Room codes must still never be `NEW` or `JOIN`.
- Points/wins/matches/achievements must be written only by trusted server code; the schema already blocks client writes.

## Part 4: Multiplayer rooms & realtime (code written, NOT yet run against a live Supabase project)

> **Verification status, read first.** Same limits as Part 3: this environment had no working `npm install` (empty `next`/`react`/`@supabase` folders), no Postgres, no Supabase project and no browser. So **I could not create a room with several real accounts on different devices, and I am not claiming it works end to end.**
> Verified here: 12 groups of pure-logic tests (`npm run test:rooms`: code format, normalisation, start rules, error texts, presence fallback), a registry-vs-SQL consistency check (6 games, 0 mismatches), a syntax pass over all 97 `.ts/.tsx` files (0 errors), and a strict type check of `rules.ts` and `types.ts`.
> **Not verified:** `npm run typecheck`, `npm run build`, the SQL migration (never executed), RLS behaviour, Realtime channels, any page rendering, and every multi-device flow. Run "How to test" below before trusting any of it. Expect to fix small things (SQL typos, a type error) on first run.

### What was added
- **Migration** `supabase/migrations/0003_rooms.sql` (run after 0001 and 0002). Reshapes `rooms`/`room_players`, adds `game_rules`, `room_join_attempts`, and the functions below.
- **All writes go through SECURITY DEFINER functions** (`create_room`, `join_room`, `leave_room`, `set_ready`, `update_room`, `start_match`, `end_match`, `room_state`, `room_heartbeat`, `list_public_rooms`). Each checks `auth.uid()`, membership, host role, room status and the game rules on the server, and returns `{ ok: true, ... }` or `{ ok: false, error }` (errors are values so the failed-attempt counter is not rolled back).
- **Client UI**: `/rooms/new` creates a real room (game, mode, max players, rounds, seconds, privacy); `/rooms/[code]` is the live lobby / running-match screen / join gate; `/rooms` also lists public lobbies; join form goes to `/rooms/CODE?auto=1`.
- **Files**: `src/lib/rooms/{types,rules,api,use-room}.ts`, `src/lib/realtime/events.ts` (channel names), `src/components/rooms/{room-view,lobby,join-gate,match-panel,settings-editor,player-slot,connection-badge,public-rooms,create-room-form,join-room-form,copy-button}.tsx`, `scripts/test-rooms.mjs`, `scripts/check-room-rules.mjs`.

### Security model
- Clients have **no insert/update/delete** on `rooms` or `room_players`, and **select only on rooms they belong to** (RLS via `is_room_member`). The old "any signed-in user can list every room and code" policies from 0001 are dropped. A client therefore cannot edit room data, change `host_id`/`status`/`revision`, mark someone else ready, or fake a match start; the match state only changes through the functions.
- **Codes**: 6 characters from a 32-letter alphabet (no I, O, 0, 1) = about 1.07 billion codes, generated from `gen_random_uuid()` (cryptographically random, no modulo bias). A code can never be `NEW`/`JOIN`. Private rooms are never listed; a non-member cannot read a room; `room_state` answers non-members and unknown codes identically; **10 wrong codes per account per 10 minutes** then `too_many_attempts` (accounts need a confirmed signup, so mass guessing is expensive). Public rooms reveal their code in the public list by design.
- **One room per account**: unique index on `room_players(user_id)`. A second room, or a second tab, never creates a second seat (same tab/other device just re-opens the same room).
- **Capacity / late join**: `join_room` locks the room row (`FOR UPDATE`), so two simultaneous joins cannot exceed `max_players`. After the match starts, new players are refused unless `game_rules.allow_late_join` (false for all games today).
- Realtime: Postgres Changes on `public.rooms` (RLS-filtered). Presence on a **private** channel `room:<room uuid>` authorised by policies on `realtime.messages` (members only). Topics use the room uuid, never the code.
- `game_rules` (min/max players, modes, late join, rejoin) is the server's copy of facts in `src/games/registry.ts`. **Keep both in sync**; `npm run test:rooms` fails if players or modes differ.

### Policies (as implemented)
- **Host**: the creator. If the host leaves, or is silent for 2 minutes while someone else is active, the oldest active member (earliest `joined_at`) becomes host.
- **Heartbeat**: every client calls `room_heartbeat` every 20 s (also when the tab wakes up or the network returns). It marks the player seen, sweeps silent players and returns a fresh snapshot (also the polling fallback).
- **Disconnect / reconnect**: the seat is kept. In a lobby, a player silent for **2 minutes** is removed. During a match the seat is kept if the game allows rejoining (`allow_rejoin`, true for all games), so the player returns to the running match with one request; if a game forbids rejoining, silent players are removed like in a lobby. Someone removed sees the join gate ("you are no longer in this room").
- **Ready**: lobby only. Host is always ready. Changing mode/rounds/seconds clears everyone's ready flag. Start needs: caller is host, room in lobby, at least `min_players`, every non-host ready (silent players are swept first).
- **Cleanup**: empty rooms are deleted at once; a room with nobody seen for 30 minutes is deleted whatever its status; `finished` rooms after 1 hour. `cleanup_rooms()` runs inside every `create_room`; optionally schedule it with pg_cron (command in the migration comments).
- `end_match` (host) returns everyone to the lobby. **Part 5 added the game engine** (the Part 4 placeholder screen is gone). Points/wins are still not written by anything (Part 3 note stands).

### Behaviour notes
- `/rooms/new` is now in `protectedPrefixes`; `/rooms/[code]` redirects guests to `/login?next=/rooms/CODE` (so an invite link works after login). `/rooms` and `/rooms/join` stay public.
- `ROOM_CODE_PATTERN` is now exactly 6 characters from the alphabet above (was 4 to 6 letters/digits). The DB constraint matches.
- `platform_stats().rooms` now counts rooms that currently exist (finished rooms are deleted), not all rooms ever created.
- Demo lobby data (`demoLobbyPlayers`) was removed.
- Invite link = `https://<site>/rooms/CODE`. Opening it shows a join screen with one button; auto-join happens only after typing the code in the join form or clicking a public room.

### How to test (do this once Parts 1 to 3 are set up)
1. Run `0003_rooms.sql` in the SQL editor. Fix any error it reports (it was never executed). In Database > Replication confirm `rooms` is in `supabase_realtime`. In Realtime settings keep "Allow public access" on unless you also make the `db:` channel private (see limits).
2. `npm run test:rooms`, then `npm run typecheck` and `npm run build`.
3. Create 3 test accounts (A, B, C). Use A in Chrome, B in a private window or Firefox, C on a phone.
4. **Create**: A creates a room (any game, max 3, private). Code and invite link appear; copy buttons work; share opens the share sheet on the phone.
5. **Join / realtime**: B enters the code on `/rooms/join`; C opens the invite link while logged out (must go to login, then land in the room and press join). A, B, C must each see the others appear **without reloading**, with names, avatars and online dots.
6. **Ready**: B and C toggle ready; A sees it instantly. A tries Start while C is not ready: refused with a message. All ready, A starts: all three screens switch to the match panel at the same moment.
7. **Limits**: a 4th account D joining a full room gets "الغرفة ممتلئة". D joining after start gets "المباراة بدأت". D entering 11 wrong codes gets the rate-limit message. A trying to open a second room gets "already in room" with a link back.
8. **Reconnect**: put B in airplane mode: badge shows reconnecting/offline, B's dot turns grey for others. Restore: B returns without action. Close B's tab and reopen `/rooms/CODE`: back in the same seat (during a match too).
9. **Host transfer**: A clicks leave: B (oldest remaining) becomes host and gets the start button, everyone sees it live. Last player leaves: room is deleted (code then gives "لا توجد غرفة").
10. **Tampering** (browser console, signed in as B): `supabase.from("rooms").update({ host_id: "<B id>" }).eq("code","<CODE>")` and `supabase.from("room_players").insert(...)` / `.update({ is_ready: true })` on another player must all fail with permission errors; `supabase.rpc("start_match", { p_code })` as a non-host must return `not_host`; `supabase.from("rooms").select()` as a non-member must return no rows.

### Known limits / not done
- Nothing above has been executed (see top). The Realtime private-channel authorisation, the `postgres_changes` filter and the `realtime.topic()` policy follow Supabase docs from memory and are the most likely places to need adjustment. If presence fails, the UI falls back to the server's heartbeat view (dots lag by up to a minute); if Postgres Changes fails, it polls every 4 s and shows "اتصال محدود".
- Seat removal needs someone still in the room (or a later `create_room`/`join_room`) to run the sweep; a lone silent player's room is removed by `cleanup_rooms` after 30 minutes. Schedule it with pg_cron if you want it prompt.
- No kick, no host-transfer button, no chat, no team assignment (teams mode is just a setting for now), no spectators.
- Leaving by closing the tab is not announced instantly; the player shows offline right away through presence and is removed after 2 minutes in a lobby.
- Game rules exist in two places (TS registry and `game_rules`); a game added to the registry also needs a row in SQL, otherwise `create_room` returns `unknown_game`.
- Only Chromium/Playwright was ever used in Parts 2 to 3; Safari and real phones remain untested. `npm audit` still unreviewed.

## Part 5: Competitive games engine (code written, NOT yet run against a live Supabase project)

> **Verification status, read first.** Same environment limits as Parts 3 and 4 (no working `npm install`, no Postgres, no Supabase, no browser). **I did not play any match with several accounts and I am not claiming the games work end to end.** The multi-account test you asked for is written below as a checklist; it still has to be run.
> Verified here: `npm run test:engine` (24 checks: clock/offset math, wake-up times per phase, device-clock-skew immunity, pixel-cell parsing, podium/ties, result texts, and a static analysis of `0004_engine.sql` and its content) and `npm run test:rooms` (still passing), a syntax pass over all 106 `.ts/.tsx` files (0 errors) and a strict type check of the pure modules.
> **Not verified:** the SQL (never executed), RLS, Realtime, `typecheck`, `build`, every screen, mobile layout, and all timing/sync behaviour between real clients. Expect to fix small things on first run.

### One engine, five games
- **Migration** `supabase/migrations/0004_engine.sql` (run after 0003). A game only differs in three places: how a round is generated (`_make_round`), how an answer is judged (`submit_answer`), and its speed weight (`_points`). Start, rounds, timer, answer intake, scoring, round end, match end and results-to-profile are shared.
- **Games** (all marked `live` in the registry; `spot-similar` is not built and `game_rules.enabled = false`, so rooms for it cannot be created and it is hidden from the create form):
  - **trivia**: 31 multiple-choice questions (4 options, shuffled per round, 3 difficulty levels).
  - **true-false**: 29 statements, "صح/خطأ", difficulty rises across the match.
  - **word-scramble**: 29 Arabic words in 3 length-based levels, letter tiles, judged on the server ignoring diacritics, alef forms, ya/alef-maqsura and ta-marbuta/ha.
  - **speed**: generated, endless: addition, subtraction, multiplication, largest number, number sequence; ranges grow with difficulty; short rounds (default 10 s).
  - **guess-image**: 10 pixel-art pictures (12x12). The picture is revealed in 6 stages by server time; **only the already revealed pixels are ever sent to the browser**, and the 4 answer options come from the other pictures. Earlier correct guess = more points.
- **Rounds are capped by the bank**: a match has `min(rounds setting, questions available)` rounds (speed: up to 30). Questions never repeat inside a match.

### Rules you asked for, and where they are enforced (all on the server)
- **Same question for everyone**: one `match_rounds` row per round; every client reads it through `match_sync`.
- **Server time only**: `started_at` / `deadline_at` are server timestamps. Clients draw countdowns from a clock offset (lowest-latency sample, refreshed every 20 s) but **`submit_answer` decides with `now()`**: before `started_at` = `not_started`, after the deadline or once the round is closed = `round_closed`. A device with a wrong clock only affects its own countdown drawing (unit-tested).
- **No duplicate answers**: primary key `(match, round, player)` plus `on conflict do nothing`, reported as `already_answered`. Also: wrong round number is refused, only players who started the match can answer, answer shape/length is validated, the client never sends time or points.
- **No score tampering**: the browser has no grant on any engine table except reading the `matches` row (no questions, answers or scores in it). Points are computed in `submit_answer`, booked to the player when the round closes, written to profiles only by `_award_match` (security definer, runs once).
- **No early answer leak**: the correct answer, other players' answers and the round's points are only returned after the round closes; the question itself is hidden during the 4 s countdown; the player's own correctness is not returned at submit time.
- **Disconnects**: the match runs on server time with or without you. A silent player simply scores 0 for rounds they miss and never holds a round up (a round closes early when every *connected* player has answered). Coming back (refresh, network return, tab wake) = the next `match_sync` returns the current round and your seat/score; this uses the Part 4 rejoin rule (`allow_rejoin`). Players who leave the room keep their score in the final table.
- **Lifecycle**: `start_match` (Part 4 function, now creates the match and round 1 with a 4 s countdown) -> question (round_seconds) -> reveal (4.5 s) -> next round ... -> last reveal -> `_finish_match` (ranks, room status `finished`, results). No cron: any client's `match_sync`/`submit_answer` advances the match when the clock says so, and it is idempotent. If nobody calls for a long time, the next round starts "now", never in the past.
- Host can cancel a running match with `end_match` (nothing is awarded) or return to the lobby after it finishes.

### Scoring (edit `_points` in SQL to rebalance)
Correct answer: `(100 + 100 * speedWeight * timeLeftFraction) * (1 + 0.25 * (difficulty - 1))`. Weights: trivia 0.5, true-false 0.5, word-scramble 0.8, speed 1.0, guess-image 1.5. Wrong or no answer = 0.

### Results sent to the central system (profiles / achievements / leaderboard)
- Only if **at least 2 players answered at least once** (so empty or solo rooms cannot farm stats). Each participant: `matches_played + 1`; winners (rank 1 with score above 0, ties all count) `wins + 1`; `points += 10 + score/10 (+25 for the winner)`. Level and win-rate are derived by the database as in Part 3.
- Achievements now unlocked by the server: `first-game`, `first-win`, `top-3` (rank 1 to 3 in a match of 3+ players), `squad` (5+ players), `host` (host of a counted match), `veteran` (50 matches), `all-rounder` (3 different games, tracked in `user_games_played`), `streak-5` (5 consecutive correct rounds in one match). All eight now have a trigger.
- Known abuse limit: two accounts you own can still play each other to farm points. Not solvable at this layer; consider per-day caps later.

### UI
- `/rooms/[code]` now shows `GameScreen` while the room is `playing` or `finished`: header (round x/N, difficulty, connection), server-synced countdown/timer bar, the game's board, live leaderboard (ticks for who already answered, +points on reveal, rank), result banner per round, and a final results screen (podium, table, points earned, host "back to lobby"). Layout is one column on phones, board + leaderboard side by side on desktop. Files: `src/components/engine/*`, `src/lib/engine/{types,rules,use-match}.ts`. The Part 4 placeholder match panel was removed.
- Room form: each game has its own default round length (`defaultRoundSeconds` in the registry); only live games are offered.

### Files
`supabase/migrations/0004_engine.sql`, `src/lib/engine/*`, `src/components/engine/*`, changes in `src/components/rooms/{room-view,create-room-form}.tsx`, `src/app/rooms/new/page.tsx`, `src/games/registry.ts`, `src/lib/games/types.ts`, `src/lib/rooms/{api,rules}.ts`, `scripts/test-engine.mjs`.

### How to test (run after 0003 and 0004 are applied; 3 to 4 accounts on different browsers/devices)
For each of the 5 games: create a room, join with the others, everyone ready, host starts, then check:
1. **Sync**: all screens show the same countdown, then the same question at the same moment; timer bars end together (within about a second). Change one device's clock by minutes: its countdown should still match the others.
2. **Answers**: answer on two devices; the leaderboard ticks show "answered" live; nobody sees correctness before the reveal. When everyone answers, the round jumps to the reveal early. Let one player not answer: they get 0 and the round ends at the deadline.
3. **Duplicates / late**: in the browser console as a player, call `supabase.rpc("submit_answer", {p_code, p_round, p_answer: 0})` twice (second = `already_answered`), after the deadline (= `round_closed`), with a wrong round number (= `round_mismatch`), and as a non-member (= `not_member`). Try `supabase.from("match_answers").select()`, `.insert()`, `supabase.from("question_bank").select()`: all must fail or return nothing.
4. **Scores**: compare the leaderboard with hand-computed points from the formula; faster answer must score more; guess-image early answer must score most. Points must not change by reloading.
5. **Guess image**: in dev tools, check the `match_sync` response: it must contain only revealed `cells`, never the full picture, `secret`, or `correct` before the reveal.
6. **Disconnect**: put a player in airplane mode mid-round, restore later: they return to the current round with their score. Close/reopen a tab during the match: same.
7. **Finish**: after the last round all screens show the same podium; profiles show `+matches_played`, `+wins` for the winner, points added; achievements appear on the profile; the global leaderboard lists them. Host presses back to lobby: everyone returns to the lobby, ready flags cleared, a second match starts normally.
8. **Cancel**: host cancels a running match (`end_match`): everyone returns to the lobby and no stats are written.

### Known limits / not done
- Nothing above has been executed (see top). Most likely first-run problems: SQL typos or type casts in `_make_round`/`match_sync`, RLS/Realtime on the `matches` table, and layout polish on small phones.
- `match_sync` is called by every client (every change, each phase boundary, and every 5 s). With 12 players that is fine; much larger rooms would need a lighter read path.
- The first-round start can be delayed by a client's network latency (the server clock is what counts, so latency costs that player a little time, never an unfair advantage).
- Question content is small (about 100 items) and written by me: review the Arabic and the facts before launch; add more through SQL `insert into question_bank` (no code change needed, but keep `game_rules`/registry in sync for new games).
- Team mode is still only a setting; all games score individually. No spectators, no chat, no sound, no per-round "who answered what" display for the live board beyond the reveal data.
- `spot-similar` has no engine and stays disabled.

## Part 6: Similarity game "اكتشف المتشابهات" + levels + admin (verified on a real Postgres and in Chromium; NOT on a live Supabase project)

> **Verification status, read first.** Unlike Parts 3 to 5, this part was executed: `npm install` worked, so `typecheck` and `build` pass, and migrations 0001 to 0005 were applied to a real PostgreSQL 16 (with a stub of Supabase's auth/realtime/storage schemas, `scripts/sql/supabase-stub.sql`).
> - `npm run test:sql` (needs a local Postgres, see `scripts/sql/run-migrations.sh`): **69 of 69** pass: 5 simultaneous players, 8 concurrent tappers, hits/misses, lock-out, early close, deadline, levels ladder, profile credit, admin API, permissions, storage policy, 0005 re-run, and a full regression of the five Part 5 games.
> - `npm run test:spot` (12), `test:engine`, `test:rooms`: pass.
> - `scripts/e2e/run.sh`: real Chromium, three players (desktop 1280x800 + phones 360x740 and 390x844), real PostgREST over the real migrations, Supabase auth/storage replaced by `scripts/e2e/gateway.mjs`. **21 of 21 passed in three consecutive runs** (earlier runs failed intermittently until the fallback poll was shortened, see below).
> - **Not verified:** a real Supabase project (Auth, Realtime, Storage upload through the real service), Safari, real phones. Realtime was absent in the browser test: the polling fallback path was what ran.

### What was added
- **Migration** `supabase/migrations/0005_spot_similar.sql` (run after 0004; safe to re-run). Tables `app_admins`, `spot_levels`, `spot_picks`, column `match_rounds.level_id`, bucket `spot-images` (public read, admin-only write into the admin's own folder), `game_rules.enabled = true` for spot-similar, 16 emoji levels (4 per tier).
- **Engine hooks (copies of the 0004 functions with small additions marked `Part 6`):** `_make_round`, `_close_round`, `start_match`, `submit_answer`, `match_sync`. Other games take the same code path as before (regression-tested).
- **Gameplay:** a level = one engine round. `submit_pick(code, round, item)`. Hit = `points_correct` + up to 50 % speed bonus. Miss = `-penalty_points` and a lock-out of `penalty_seconds` (server-enforced; locked players can not tap anything). A player is "done" when all targets are found (that is their match_answers row, which also lets the round close early). A round's points for a player never go below 0. Players who found only some targets are booked at close (a `{done:false}` answer) and count as participants but not as a "correct round".
- **Levels:** tier 1 to 4 chosen by match progress (round n of N uses tier ~ 1 + 4(n-1)/N), never repeating inside a match; items shuffled once on the server; time, points and penalties come from the level, not from the room's seconds setting (`levelTimed` in the registry hides that slider). Fallback: if every level is deleted/disabled mid-match a built-in emergency level is used so the match can not wedge.
- **Secrecy:** targets live only in `match_rounds.secret`. During a round the browser gets only its own taps, hits and misses, and a per-player `found` counter in the board. Targets are revealed when the round closes.
- **Admin** `/admin/levels` (404 for non-admins; every SQL function re-checks `is_admin()`): list, filter by tier, create, edit, duplicate, enable/disable, delete (two-step), emoji paste, image upload (cropped to 384 px square WebP in the browser), reference picture, tap-to-mark targets, all numbers. Server validation mirrors `src/lib/spot/rules.ts` (a test keeps the limits equal).
- **Client:** `src/lib/spot/*`, `src/components/spot/*`, `src/components/admin/*`, `src/app/admin/**`; `GameScreen` renders `SpotBoard` for the new slug; leaderboard shows found counters; results label "مكتملة".

### Make someone an admin (SQL editor, once)
`insert into public.app_admins (user_id) select id from public.profiles where lower(username) = lower('USERNAME');`

### Bugs found by running the code (fixed)
- Pre-existing TS error in `use-match.ts` (React 19 `useRef` needs an argument) blocked `tsc`.
- After a round closed, players with partial progress saw "completed the level" (`me.answered` becomes true when the server books their points). The UI now reads `me.answer.done`.
- Without realtime, a player waiting for others could miss the 4.5 s reveal (poll was 5 s). Waiting players now poll every 2.5 s.

### Known limits / not done
- Deleting a level or replacing its image does not delete the files already uploaded to storage.
- Team mode is still not implemented (spot-similar is FFA only).
- Level images are public by design (only the answers are secret). Content moderation of uploads is up to the admin.
- Tapping very fast on a slow connection: each tap is a request; the server serialises them per match. 8 simultaneous players were tested; larger rooms were not.
- Test tooling is not part of the app: `scripts/sql/*`, `scripts/e2e/*` (needs the PostgREST binary and `@sparticuz/chromium`, installed as devDependencies).

### How to test on a real project
1. Run `0005_spot_similar.sql`. 2. Make yourself admin (SQL above). 3. Open `/admin/levels`: 16 levels; upload an image, mark targets, save. 4. Three accounts on different devices: create a spot-similar room, ready, start; check same grid, same countdown, wrong tap lock-out, early close when all finish, reveal, final table, profile points. 5. Confirm in the browser console that `supabase.from("spot_levels").select()` and `from("spot_picks")` fail, and that the `match_sync` response never contains `targets`/`secret` before the reveal.

## Part 7: Points, rewards, rankings and the last-place penalty (verified on a real Postgres and in Chromium; NOT on a live Supabase project)

> **Verification status.** `npm run test:sql` **109 of 109** (69 Part 6 + 40 new, `scripts/test-points-sql.mjs`), `npm run test:points` 9/9 (pure logic), `npm run test:e2e-points` **12 of 12** in real Chromium (real PostgREST over the real migrations, auth stand-in as in Part 6), `tsc --noEmit` and `next build` pass. Not run on a live Supabase project or real phones.

### Design (no second system)
- **One balance** = `profiles.points`, the same number that was already the leaderboard score. Nothing was duplicated or deleted.
- **One door**: `_points_apply` is the only function that changes it (locks the row, cuts a deduction at the balance, writes a ledger row). Browser roles have no write on the ledger, the settings or any profile counter; every internal function is revoked from `anon`/`authenticated`.
- **Ledger** `points_ledger`: kind, `delta` (what the rule asked), `applied` (what really changed), `balance_after`, game, rank, numbers behind the reason. No foreign key to the match, so history survives the room cleanup. Unique indexes stop a second booking of the same rule for the same player and match.
- `matches.outcome`: `completed` / `cancelled_host` / `cancelled_server`. Only `completed` matches reach rewards or the penalty. `end_match` now labels host cancellations.
- Counters added to profiles: `podiums`, `last_places`.

### Rules (defaults, all editable in `/admin/points`, globally or per game)
participation +10, performance = match score / 10, per-correct bonus 0, 1st +25, 2nd +15, 3rd +8, **last place -30**, minimum 2 players who answered. Part 5's formula (10 + score/10 + 25) is unchanged; 2nd/3rd bonuses and the penalty are new.
- **Last place** = highest final rank. Everyone tied there is penalised. Balance never goes below 0 (a cut or zero-effect penalty is still logged, `applied` shows what was taken). Not applied twice (finalized flag + unique index + per-player `settled`). No penalty on cancelled matches.
- Order per player: rewards first, then the penalty on the balance at that moment.
- If **everybody** shares the same rank there is no last place and nobody is penalised.
- 2nd/3rd bonuses are not given to a player who is in the last place.

### Screens
`/points` (balance, rank, stats, latest rewards, latest deductions, filterable paged history with the reason of each entry, rules), results screen (what you earned/lost in the match), `/leaderboard` (live: refreshes every 20 s and when the tab returns, shares ranks on equal points, my rank card), header balance chip, `/admin/points` (admin only; 404 for others), profile tiles. Migration: `supabase/migrations/0006_points.sql` (run after 0005, safe to re-run). Admin tools: `admin_void_match` reverses a match cancelled for a server fault (rewards taken back, penalty refunded, counters rolled back; achievements are not revoked).

### Change to an older test
`test-spot-sql.mjs` (Part 6) asserted that a player tied for last keeps the participation points. With the new rule D is penalised (10 -> 0) and E gets a zero-effect penalty row; the assertion was updated to that.

### Known limits / not done
- A player who joins and never answers is still ranked last and penalised if others scored. Collusion/multi-account farming is not detected (needs real usage data).
- Level is derived from points, so a penalty can lower it.
- Ranking window query is fine for thousands of players; add a materialised ranking if it grows far beyond that.
- Hosted Supabase: apply 0006, and the settings/penalty values live in the DB (not env).
- Part 8: see below.



## Part 8: Admin dashboard and launch preparation (code written; the SQL and the screens were NOT executed)

> **Verification status, read first.** This environment had no network: `npm install` left empty packages, there is no Postgres and no browser. So **0007_admin.sql was never run, `tsc`/`next build` were not run, no screen was opened, and no game was played.** What ran and passed: `npm run test:pure` = rooms (12 groups), engine (24), spot (12), points (9), **admin (25)**; and `npm run check:prod`. The admin tests are pure logic plus *static analysis* of the SQL and the TS (they prove structure, not behaviour). Expect small first-run fixes (SQL typo, type error). Part 7's 109 SQL tests and 12 e2e tests were not re-run.

### What was added (nothing from Parts 1-7 was rebuilt)
- **Migration `0007_admin.sql`** (after 0006, safe to re-run): `user_bans`, `admin_audit`, `app_errors`, `match_archive` (+ view `admin_matches_v`), ledger kind `admin_adjust`, triggers that stop a banned account from taking a room seat or answering, a BEFORE DELETE trigger on `rooms` that archives its matches (cleanup deletes rooms after an hour, which used to erase match history), and 19 `admin_*` functions + `log_client_error`. Each `admin_*` function starts with `is_admin()`; no table here is readable by browser roles; the API is granted to `authenticated` only.
- **Pages** (all server-guarded, 404 for non-admins, no-store, noindex): `/admin` overview, `/admin/users`, `/admin/games`, `/admin/matches` (rooms, matches, problems), `/admin/logs` (errors, audit), plus `/admin/levels` and `/admin/points` from Parts 6-7 (points now also shows the global ledger). Admin link in the header and the mobile More page (shown only to admins).
- **Users:** search (name / player code / e-mail), filters, account data (e-mail only in the detail view), ban / unban with reason (also sets Auth `banned_until`, removes the player from his room), last matches and ledger, add/deduct points or set the balance (reason required, cut at 0, logged in ledger and audit).
- **Games:** list with live numbers, enable/disable (disabled = no new rooms; running matches finish), edit server rules, register a new game's rules (always created disabled: a playable game still needs its round generator/judge in SQL and a registry entry, see `src/games/_template`).
- **Competitions:** live rooms with seats and connection dots, close room (cancels a running match first), match list (running/completed/cancelled, live + archived), match detail with ledger, cancel a match (uses `admin_void_match`: reverses rewards and penalty), stuck-match / silent-room detection.
- **Errors:** `src/app/error.tsx` reports render errors (rate limited, 20 per 10 min per account) to `/admin/logs`.
- **Tamper protection:** unchanged and still the only path: results are produced by the match functions with server time; admins can only *void* a match, never edit a score. All points changes go through `_points_apply`.
- **Production:** `DEPLOY.md` (Arabic run/deploy/acceptance guide), `scripts/check-production.mjs` (`npm run check:prod`: secrets scan, .env files, service-role usage, headers, migration order, env validation), HSTS header, `/admin` no-store, `.gitignore` covers `.env.production*`.

### Known limits / not done
- **Never executed:** 0007 SQL, all new screens, real-device and Safari behaviour, Supabase Realtime/Auth/Storage on a live project, typecheck and build. Parts 3-5 (SQL on Supabase) are in the same state.
- Admins are added/removed by SQL only (by design). No account deletion, no CAPTCHA wiring, no Content-Security-Policy, no pagination of the rooms tab, no export, no push alerts for errors.
- Ban: an already open session can stay valid until its token expires (up to 1 h); meanwhile seats and answers are blocked by triggers. A blocked join returns a generic network-style error to the banned player (no dedicated message screen).
- Disabling a game does not stop its running matches. `match_archive` only keeps matches of rooms deleted after this migration; `admin_cancel_match` works on live matches only, not archived ones.
- "Active players" counts players who took part in a match in the last 7 days (live or archived); there is no per-page-view tracking.
- Question bank (~100 items) and 16 emoji levels are real seed content, not test data; review the Arabic and facts. No fake users are seeded. Demo data (`lib/demo.ts`) only shows when Supabase is not configured.
- Account-farming between accounts one person owns is still not detected.


## Content Part 1: Free AI-assisted content system (foundation; the SQL and the screens were NOT executed)

> **Verification status, read first.** This environment had no Postgres, no network and no TypeScript compiler (`node_modules` is absent), so **`0008_content.sql` was never run, `tsc`/`next build` were not run, the admin screen was never opened, and nothing was imported or published for real.**
> What ran and passed: `npm run test:content` (**32 groups**: pure logic of `src/lib/content/rules.ts`, static analysis of the SQL, TS-vs-SQL limit checks) and the whole existing pure suite unchanged (`test:rooms` 12, `test:engine` 24, `test:spot` 12, `test:points` 9, `test:admin` 25), plus `npm run check:prod` (0 failures). The static SQL tests prove structure (privileges, `is_admin()` first, nothing earlier redefined), **not** behaviour. Expect small first-run fixes (SQL typo, a type error in the TSX). Part 7's 109 SQL tests and 12 e2e tests were not re-run.

### What was found (before any change)
- The engine reads `question_bank` directly for trivia, true-false, word-scramble and guess-image; spot-similar reads `spot_levels`; **speed has no bank** (its rounds are generated in `_make_round`).
- Admin area already had `is_admin()`, `_audit`, `admin_audit`, the `rpc` wrapper, `requireAdmin` and the tab bar; this part reuses all of them.
- Browsers have no grant on question tables, and `match_sync` already hides answers during a round. Unchanged.

### Design (nothing rebuilt)
The pipeline sits **in front of** the existing tables. Imported items are validated, stored in `content_items` (admin only), reviewed, and only then **copied** into `question_bank` / `spot_levels`, so the engine, points, ranking and matches are untouched (no earlier migration or engine function was modified; a test asserts it).

1. Admin picks game, category, difficulty, count, gets a ready Arabic prompt (copy button) for the free Claude app.
2. Pastes the JSON. The page reads it tolerantly (code fences, text around, `{items:[...]}`), checks the format instantly, then **dry-runs on the server** (writes nothing) or imports.
3. Server validation per item: required fields and types, one clear correct answer, game/difficulty fit, inappropriate words, exact duplicates (fingerprint) and near duplicates (80 % shared words, short words ignored) against the live bank, the review queue and the batch itself.
4. Items that need a fact check (trivia, true-false, guess-image, spot "pick all..." levels) land as `pending_review`; machine-verifiable ones (word-scramble, spot with a reference picture) land as `approved`. Publishing is always an explicit admin action and only for `approved` items.

### Files
- **Migration** `supabase/migrations/0008_content.sql` (after 0007, idempotent): tables `content_batches`, `content_items` (game, kind, category, difficulty, payload with the correct answer and options, source, review status, created date, dedupe fingerprint, batch, published id), `content_blocklist`; helpers `_content_words`, `_content_sim`, `_content_flagged`, `_content_check`; admin functions `admin_content_import(game, items, dry_run, note)`, `admin_content_list`, `admin_content_review`, `admin_content_publish`, `admin_content_delete`. Browser roles get no table access at all.
- **New**: `src/lib/content/rules.ts` (validation mirror, similarity, parser, prompt builder, Arabic texts), `src/lib/content/api.ts`, `src/components/admin/content-manager.tsx`, `src/app/admin/content/page.tsx`, `scripts/test-content.mjs`.
- **Edited (small, additive)**: `admin-nav.tsx` (tab "المحتوى"), `src/lib/admin/rules.ts` (4 audit labels), `package.json` (`test:content`, added to `test:pure`), `scripts/check-production.mjs` and `DEPLOY.md` (migration list now ends at 0008).

### Formats the model is asked to produce (answers are TEXT or booleans, never indexes it could miscount)
- trivia: `{category, difficulty 1-3, prompt, choices[4], answer: "<text of the right choice>", note}`
- true-false: `{category, difficulty, prompt, answer: true|false, note}`
- word-scramble: `{category, difficulty, answer: "<one Arabic word>", alternatives: []}`; length 3-4 / 4-6 / 6-9 letters for difficulty 1 / 2 / 3; alternatives must be anagrams.
- guess-image: `{category, difficulty, name, rows: [12 strings of 12 chars from ".roygblpnwk"]}`
- spot-similar: `{category, difficulty 1-4, title, prompt, reference|null, items: [{e, match}]}`; the server derives the target indexes and checks them against the reference picture.

### How to apply the migration without repeating anything
1. Make sure 0001 to 0007 were already applied (`select to_regclass('public.admin_audit')` must not be null).
2. Run `0008_content.sql` once in the SQL editor. It is idempotent (`if not exists`, `create or replace`, `on conflict do nothing`), so an accidental second run changes nothing. It creates no table that existed before and alters none.
3. You must already be an admin (see Part 6: insert into `app_admins`). Open `/admin/content`.

### How to test on a real project (do this before trusting it)
1. `npm install && npm run typecheck && npm run build`, then `npm run test:pure`.
2. Apply 0008. Open `/admin/content`: pick trivia, build the prompt, paste it in Claude, paste the JSON back, press "فحص بدون حفظ", then "استيراد المقبول".
3. Import the same JSON again: every item must be refused as duplicate. Change one word of a question: near-duplicate must trigger only at 80 % shared words.
4. Review tab: approve a trivia item, publish it, then create a room for trivia and confirm the question can appear. Check in the browser console that `supabase.from("content_items").select()` returns an error and that `match_sync` still never contains the correct answer before the reveal.
5. Repeat with word-scramble (auto-approved), guess-image (the pixel preview must match the name), spot-similar (published level appears in `/admin/levels` and is playable).
6. Non-admin account: `/admin/content` is a 404 and `supabase.rpc("admin_content_list")` returns `forbidden`.

### Known limits / not done (Part 2 not started, by your instruction)
- **Never executed**: the SQL, the screen, the build. Most likely first-run problems: a regex or cast in `_content_check`, `jsonb` operator precedence, a TSX type error.
- **Speed (math challenges) is not importable**: its rounds are generated by code, there is no bank to fill. Supporting stored math questions needs an engine hook in `_make_round`; decide that in Part 2.
- Near-duplicate detection is word overlap only (no meaning); a paraphrase with different words passes. The blocklist is a short first net (17 terms, editable by SQL in `content_blocklist`); the admin review is the real gate. No edit-in-place for imported items (reject and re-import).
- Publishing a spot level makes it live at once (`enabled = true`, numbers by tier as in the seed levels). A published item can not be unpublished here: manage it in `/admin/levels` or SQL.
- The prompt does not yet tell Claude which questions already exist (would need a safe admin-only export of existing prompts).
- Imported rows keep the correct answer inside `content_items.payload`; it is readable only through admin functions.
- `guess-image` quality depends on the model's pixel art; the review screen shows a preview for exactly that reason.

## Content Part 2: speed content bank, prompt samples, smarter duplicate detection
- **New migration `0009_content_speed.sql`** (needed because round generation, validation and import live in the database). Wraps `_make_round` and `_content_check` as `*_base`, replaces `admin_content_import`, adds `admin_content_samples`, `_content_core`, `_content_near`, `_content_existing`. No table changes, 0001-0008 untouched, safe to re-run. **If 0004, 0005 or 0008 is re-run, run 0009 again.**
- Speed item: `{category, difficulty 1-3, prompt (8-120), expr? (<=40), choices[4] (<=30), answer, note?}`; every item needs admin review. A round uses a stored item of its difficulty if one is unused in the match, otherwise the code generator. Answer time stays the room's setting; scoring unchanged.
- Duplicates: compared with the bank, the queue and the batch; the matching question is shown. Speed items with `expr` are compared exactly.
- Verified on local Postgres 16 with the Supabase stub: `test:sql`, `test-content-sql.mjs`, `test:pure`, `tsc`, `next build`. **Not verified:** a live Supabase project, the screens in a browser, `test:e2e-points`.
- Limits: similarity is word based, so paraphrases using synonyms can pass, and a reworded question with few words may be flagged wrongly; admin review remains necessary. Apply 0009 before deploying the new UI (samples and speed import need it).

## Status audit, 2026-12-21 (after Content Part 2; no development done)
This section supersedes older "never executed" notes where they conflict.

**Done**
- Parts 1-8 and Content Parts 1-2: code present. Migrations 0001-0009 present, contiguous, apply to a fresh local Postgres 16 (Supabase stub). 0008 and 0009 also re-run cleanly in that order.
- Re-run and passed: `test:pure`, `test:sql` (content 8, spot 69, points 40), `tsc --noEmit`, `next build`, `check:prod` (0 failures, 2 warnings: demo data used when Supabase is unconfigured; env variables not set).

**Not done / not verified**
- Nothing verified on a live Supabase project (Auth, Realtime, Storage, RLS as hosted). Whether any migration is applied there is unknown.
- Screens not opened in a browser in this audit; `test:e2e-points` and `scripts/e2e/run.sh` not run.
- No SQL behaviour tests for Part 8 admin functions (0007 only applies cleanly).
- Content import/publish has no SQL behaviour test for word-scramble, guess-image or spot-similar; `admin_content_delete` is untested.
- `HANDOFF.md` and `DATABASE_MIGRATIONS.md` do not exist in the project or in the received ZIP. Migration order is in `DEPLOY.md`.
- Content Part 3: no specification exists in the project; not started.

**Next logical step:** deploy to a free Supabase project, apply 0001-0009, and run the acceptance steps in `DEPLOY.md` and the content sections above.

## Full audit in a local browser, 2026-12-22 (report only; no code changed by this audit)
**Checked (local Postgres 16 + PostgREST + stand-in auth, headless Chromium at 360px and 1280px; no real Supabase):**
- `test:e2e-points` 12/12 passed. `scripts/e2e/run.sh` (spot-similar) 20 passed, 1 failed: a navigation timeout on guest `/admin/levels`; a direct request returned 307 to login, so likely a flake, not reproduced.
- 30 pages visited (guest, player, admin; phone and desktop): no horizontal overflow, one `h1` each, no page errors. Lobby and play screens captured for trivia, true-false, word-scramble, speed. guess-image play screen was not captured (timeout).
- Admin pages redirect guests to login (307).

**Found (priority order)**
1. Working tree contains changes not recorded here (new `0010_speed_variety.sql`, home page, button/card, number-format and points-test edits). With them: `test:pure` fails (`test-points.mjs:52`, expected `bad_value`) and `test:sql` fails ("0010: every generated speed answer is correct", wrong answers generated). Must be settled before any further work.
2. Premium tier is a label only (guess-image, spot-similar): nothing enforces it and `/pricing` says no paid plans exist. Product decision needed.
3. Content is thin: trivia 31, true-false 29, word-scramble 29, guess-image 10 (difficulty 1 only), spot levels 16, no stored speed items. Repeats within a few matches.
4. 4 to 22 buttons/links per page are under 36px high (touch target); admin tab strip is clipped at the edge without a scroll hint; header points chip is a bare number.
5. Cairo font swaps Latin digits for Arabic-Indic ones under `lang="ar"`, so raw (unformatted) numbers and formatted ones can mix. Recheck in a browser after the in-tree number-format fix.
6. Not verified: guess-image gameplay in a browser, reconnect during a match (browser), word-scramble and trivia e2e, admin content screens end to end, any live Supabase behaviour.

**Proposed order:** (A) fix the two failing checks and document the in-tree changes; (B) design system + home page; (C) game screens and round results/animations; (D) content variety (code templates, vetted bank, speed bank); (E) rooms, reconnect, profile, achievements; (F) admin UX; (G) touch targets, accessibility, performance; (H) browser tests for all six games.
