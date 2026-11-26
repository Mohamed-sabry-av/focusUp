# FocusUp — Decision Log

Last updated: 27 November 2026 (re-plan, W5–W7) · First written 2 October 2026 from a grill session with the founder.

## How to read this

| Document | Role |
|---|---|
| `docs/SPEC.md` (v1.2, 27 Nov 2026) | Product truth: what to build and why. Already includes every decision below. `docs/FocusUp_SPEC_v1.1.docx` is the Word export of v1.1 (not regenerated for v1.2) |
| **This file** | Why each v1.1 change was made. If the spec and this file ever disagree, the newest entry wins and the spec gets updated |
| `AGENTS.md` | Code rules: how to build it |
| `plan/prd-phase-*.json`, `tasks/phase0` | **Retired.** April task lists (Cal.com era, statuses never updated). Kept for history only |

Everything in the spec not listed below still stands: 25/50/75-minute sessions, 15-minute start
slots up to 14 days ahead, free tier 6 sessions/week, strikes (5 in 30 days → 3-day suspension),
reminders, dashboard, admin panel and analytics events.

## Decisions — 2 Oct 2026

### Product

| # | Area | Decision | Overrides |
|---|---|---|---|
| P1 | Experience | Match the Focusmate experience unless a row below says otherwise | — |
| P2 | Calendar | Booked slots show other users' first name + photo. Privacy setting "hide my photo" shows initials instead | — |
| P3 | Camera | Optional, chosen per booking. Soft preference, same as Quiet: a camera-off user is matched with a waiting camera-off user first; if none, with a camera-on user, and the partner sees a "Camera off" badge (avatar + name shown). First set to "required" in this session, then reversed by the founder the same day | Spec #12 (camera was a hard filter) |
| P4 | Quiet mode | Soft preference. At booking, a Quiet user is matched with a waiting Quiet user first; if none is waiting, with a non-Quiet user, and the partner sees a "Quiet mode" badge | Spec #13 |
| P5 | Matching filters | **Hard:** same start, same duration, not blocked (either way), account active, same gender if either side asked. **Soft:** camera on/off, Quiet, Desk/Walk. **Priority:** favorites | Spec §5.2 |
| P6 | Match timing | A match locks at booking. The partner only changes if they cancel or no-show. T-10 relax for "flexible" bookings now only drops same-gender | Spec §5.3 |
| P7 | No-show | Rematch offered at T+1 min. Solo session offered at T+3 (no quota, no strike). Absent user marked NO_SHOW + 1 strike at T+5 | Spec §5.3–5.4 |
| P8 | Room tools (v1) | Goal + check-out (tasks done, 1–5 rating), report & block, text chat (LiveKit data channel), task list (≤ 10), screen share (opt-in, never auto-start) | — |
| P9 | Sign-in | Email + password (verified) and Google only. No phone OTP or Facebook, not even after the beta | Spec #20 |
| P10 | Minors | No age restriction (founder's decision). **Accepted risk**, see Risks | — |

### Technical

| # | Area | Decision | Overrides |
|---|---|---|---|
| T1 | Hosting | One server, one IP, one domain. Subdomains allowed. Provider and region chosen before the beta (see Open questions) | Spec #31 |
| T2 | Backend | One REST backend: `apps/api` (controller → service → repository). Delete `apps/server`, `packages/api` (oRPC wrapper) and `packages/db` (empty scaffold) | Better-T-Stack scaffold |
| T3 | API contracts | All Zod input **and** response schemas live in `packages/shared-types`. Web calls the API through one typed fetch helper, no hand-written types in hooks | — |
| T4 | Auth | Migrate to Better Auth now, before other features. Remove the custom JWT code (it has a hard-coded fallback secret, and verification emails are never sent). **Done 2 Oct 2026** on `feat/better-auth` (PR 1 of 2); see T12–T15 | Current code |
| T5 | Jobs | pg-boss: jobs stored in Postgres (own `pgboss` schema), retries, backoff and schedules built in. Jobs are queued right after the booking is saved, outside the Prisma transaction (no raw SQL), so every handler re-checks booking state and a reconcile step re-creates missing jobs at worker startup and every 15 minutes. Redis and BullMQ are removed when the workers are rewritten in week 6. Compared on 2 Oct against keeping BullMQ and a custom Postgres scheduler: pg-boss needs no extra service and less of our own code | BullMQ code (matches spec v1 §9.1) |
| T6 | Realtime | Keep socket.io for match, rematch and in-app notifications. Email + Web Push when the tab is closed | Spec §9.2 (polling) |
| T7 | Join/leave truth | LiveKit webhooks (signature-verified) record who joined and left. No-show and strike logic uses them, never the browser's word | — |
| T8 | Video quality | Dynamic: VP8 simulcast with 3 layers (about 180p / 360p / 720p), `adaptiveStream` + `dynacast` on, so each partner gets what their connection can handle. "Data saver" user setting caps the user's video at 360p. Full HD both ways can reach ~1.3 GB per 50-min session | Old preset: 540p30, 1.5 Mbps, VP9 |
| T9 | Payments | Paymob (Egypt) + an international card provider (TBD). Never Stripe (it doesn't support Egypt-based merchants). Built after the beta | AGENTS.md (Stripe) |
| T10 | Database | Create a baseline Prisma migration from the current schema. `db push` is not allowed from then on | — |
| T11 | Backups | Not now. **Revisit before beta invites go out** | — |
| T12 | Auth: users | Better Auth reuses our `User` table (`name` → `displayName`, `image` → `avatarUrl`); login sessions live in `AuthSession` (our `Session` is the focus session). Usernames are generated by the server, never asked at sign-up (the spec says onboarding is name + photo only). Sessions last 7 days; the middleware bypasses the 15-minute cookie cache so a revoked session, ban or deactivation applies at once | — |
| T13 | Auth: verified email | A verified email is required to **book and to join a session**. Login stays open, so unverified users can still see the dashboard. Google sign-ups count as verified | Spec §6.3 ("before the first session") made stricter |
| T14 | Auth: email | Verification and reset emails go through Resend. No Resend account yet: in development they are printed in the API log. **A sending domain and Resend key are required before beta invites** (the verified-email gate would lock beta users out otherwise) | — |
| T15 | Auth: tests | `bun run test:integration` runs the real flows (sign-up, verify, sign-in/out, reset, ban, rate limit) against a real `focusup_test` database. Not in the pre-commit hook | — |

### Core: booking and matching (M)

| # | Area | Decision | Overrides |
|---|---|---|---|
| M1 | Core: scope | Booking + matching v2 ships in two PRs: backend (schema, rules, strikes, favorites, real-database tests) first, then the UI (booking options, badges, hide-photo, strike screens) | — |
| M2 | Desk/Walk | Included now as a soft preference (it orders candidates, never blocks a match) | Spec #14 confirmed |
| M3 | Same-gender | **Deferred until after the beta.** No gender field, no hard filter, no T-10 relax step for now | Spec #17, #18, §5.2, §5.3 |
| M4 | Free quota | 6 sessions per Monday-Sunday week in the user's timezone is built (`QUOTA_ENFORCED`), but **switched off during the beta** and turned on with payments at launch | Spec §5.1 timing |
| M5 | Matching rules | Hard: same start and duration, not blocked either way, partner active, not banned, not suspended. Soft ordering: favorite, same camera, same Quiet, same Desk/Walk, longest wait. Match locks at booking. Concurrent bookings are serializable and retried a fixed 3 times | Spec §5.2 (camera and Quiet as hard filters) |
| M6 | Strikes | `Strike` records (no counter). A strike comes from a no-show, a late cancel (under 1 hour) or an admin. 5 inside a rolling 30 days suspend the account for 3 days (signing in still works). A booking earns at most one strike per reason. Permanent bans stay an admin action only | Old rule: permanent ban at 5 |
| M7 | Booking limits | At most 14 days ahead and 3 upcoming bookings; no overlap with your own bookings. Cancelling a matched booking at least 1 hour ahead is free (session given back); later is a strike and still counts | — |
| M8 | Bug fixed | A cancelled booking used to block rebooking the same slot (unique key on user, slot and duration). Replaced by an index plus a transactional overlap check | — |

### Core: booking UI (U)

| # | Area | Decision | Overrides |
|---|---|---|---|
| U1 | Booking sidebar | Follows the Focusmate layout: Book on top, Session Settings (Duration, My Task = Desk / Moving / Anything, Quiet Mode with a note, Prefer Favorites), and an "N Sessions Selected" list. Booking works from the calendar (a card per slot with Book and Clear), the sidebar Book button, and the bottom "Book N sessions" bar | — |
| U2 | No "Now" button | Instant booking stays out of the beta (spec #10); the sidebar has no Now button | — |
| U3 | Camera | No camera switch when booking (founder). The camera is chosen when joining the session. Bookings are stored camera-on; the backend field stays for later | Spec #12, P3 |
| U4 | Anything / Prefer Favorites | "Anything" is a task value (`ANY`) that fits every other task; it is the default. Prefer Favorites is on by default; when off, favorites get no priority (only the requester's switch counts) | M5 |
| U5 | Waiting people | Click adds the slot to the selection (no instant booking). Badges for Quiet and Moving, a gold ring and star for favorites, initials when the photo is hidden. Hover card has a star to favorite | — |
| U6 | Multi-booking | One result per slot ("Matched with Layla", "Waiting for a partner", or the reason it failed); failed slots stay selected | — |
| U7 | Suspension and strikes | Red banner and disabled Book while suspended; strike counter ("2 of 5") shown once there is a strike | — |
| U8 | Privacy | Hide my photo (initials for others; the server never sends the photo URL) and Data saver, in Settings > Preferences. Gender row removed (deferred) | — |

### Process

| # | Area | Decision |
|---|---|---|
| W1 | Branches | `master` is always deployable. One short branch per change (`feat/…`, `fix/…`, `docs/…`), merged into `master` by PR. The old stacked branches were all contained in `master` on 2 Oct 2026 |
| W2 | Build order | Foundation first (see below) |
| W3 | Closed beta | **Monday 11 January 2027** (was Friday 20 November 2026, see W5). No payments, invited users only (NTI + friends) |
| W4 | Beta success | Checked at the beta review (around 12 February 2027): ≥ 80% of bookings get a partner · ≥ 95% of sessions connect video within 10 s · ≥ 40% of beta users book a 2nd session within 7 days |

### Re-plan (27 Nov 2026)

| # | Area | Decision | Overrides |
|---|---|---|---|
| W5 | Beta date | Moved to **Monday 11 January 2027**. On 20 November the room screen, background jobs, notifications, the production server, the admin panel, legal pages and analytics were still missing (nothing was committed after 3 October). The new date leaves room for the server, network tests and a friends-only week after the holidays. The phases and their targets are in `docs/SPEC.md` §13 | W3, spec #44 |
| W6 | Delivery | The remaining phases run as parallel Claude Code sessions. Each gets its own git worktree and branch, dev database, test database (`INTEGRATION_DB_NAME`), ports and list of files it owns. A phase is done when type checks, unit tests and integration tests pass and it is one PR to `master`. One session coordinates and checks each PR; the founder merges them on GitHub with a merge commit (not squash), so branches built on top of an open PR stay clean | — |
| W7 | Translations | v1 is not built i18n-ready (founder). Arabic in v2 means a pass over every screen | Spec §3.2 [R] "build v1 i18n-ready" |

### Session room (3 Oct 2026)

| # | Area | Decision |
|---|---|---|
| R1 | Presence | Who is in the room is written **only** from signature-verified LiveKit webhooks into Postgres (`SessionParticipant`). The Redis join set is gone, so the move to pg-boss does not depend on Redis for presence |
| R2 | Delivery | Two PRs: PR C = backend (webhooks, token grants, lifecycle, no-show, rematch, solo, tasks, report); PR D = room screen |
| R3 | Pre-join | A Focusmate-style screen before entering: camera preview, device pickers, camera on/off. The camera choice lives here, not in booking |
| R4 | Quiet | Enforced by the token: a Quiet person gets no microphone source, whatever the browser does |
| R5 | Keep going | "Keep going 15 min" is **per person**: the partner may leave at the normal end. At most twice, offered from 5 min before the end until 2 min after. Never counts toward quota or strikes |
| R6 | Check-out | Tasks done + 1-5 rating + a short note. **No voice notes in the beta** (needs file storage); they move to v2 |
| R7 | Re-match | At T+1 and T+2, two people who are each alone (in the room, partner absent) at the same start and duration, and not blocked, are paired. Their old sessions stay so the absent partners still get the T+5 strike; the new session is a normal one |
| R8 | Solo | At T+3 a person who is in the room may continue alone: no quota, no strike for them. If the partner arrives later, it becomes a normal session again |
| R9 | Ending | A session completes when its time is up (or when LiveKit reports the room closed after the end). Leaving early does not end it for the partner. **Report and leave** ends it for both, blocks both ways, and never strikes automatically |
| R10 | Chat | Over the LiveKit data channel, not stored. The reporter's browser sends the last 50 lines with a report |
| R11 | Report text | All report text (description and chat) is plain text; HTML is removed |

## Target architecture (one server)

```
example.com           → Caddy (TLS) → Next.js (apps/web)
example.com/api/*     → Caddy       → apps/api (REST, Better Auth, socket.io)
                                      worker container (same image, pg-boss workers)
rtc.example.com       → Caddy       → LiveKit signaling (WSS)
turn.example.com:443  → Caddy layer4 (SNI routing) → LiveKit TURN/TLS
UDP + TCP 7881        → LiveKit media (direct)
Postgres 17           → internal network only (no Redis)
```

Serving the API under the same origin (`/api`) avoids CORS and cross-site cookie problems for
Better Auth. LiveKit runs as its own Compose project so app deploys never restart it and never
cut live sessions. `infrastructure/livekit/livekit.yaml` must move from the dev key and
`use_external_ip: false` / TURN disabled to real keys from env, external IP, and TURN on.

## Build order to the beta (October plan)

Superseded on 27 November 2026 by the phases in `docs/SPEC.md` §13 (W5). Kept for history.

| Weeks | Dates | Work |
|---|---|---|
| 1 | 5–9 Oct | Cleanup: one backend, delete scaffolds, ignore the `livekit/` and `meet/` reference clones, baseline migration, shared contracts. Better Auth (email + Google, verification and reset through Resend) |
| 2–3 | 12–23 Oct | Schema for the new rules (booking preferences, Favorite, Strike, SessionTask, Notification, PushSubscription). Matching v2 (P4–P6). Calendar showing people (P2) |
| 4–5 | 26 Oct–6 Nov | Session room: dynamic video + Data saver, goal/check-out, chat, tasks, screen share, report & block, LiveKit webhooks, reconnect, rematch T+1 / solo T+3 |
| 6 | 9–13 Nov | Jobs + notifications: pg-boss replaces BullMQ (Redis removed); reminders (email + .ics + push), T-10 relax, no-show at T+5, strikes, reconcile. Server + domain live |
| 7 | 16–20 Nov | Dashboard (stats, streak, history), admin reports queue, analytics events, connection tests on Egyptian networks → **beta Fri 20 Nov** |

## Open questions

| Question | Needed by |
|---|---|
| Server provider + region, and the domain name | ~11 Dec (the server goes live by 23 Dec, SPEC §13) |
| Backups (T11) | Before beta invites |
| Resend account + sending domain (T14); needed so verification and reset emails reach beta users | Before beta invites |
| Google OAuth credentials (create the client in Google Cloud Console) to test Google sign-in end to end | Before beta |
| Product name (spec #1) | Before buying the domain |
| Subscription price; international card provider | Before payments work (after beta) |
| Minors policy (P10) | Before NTI/ITIDA partnership, app stores, public launch |
| Chat retention, quota week definition, auto-suspend threshold (spec §14) | Before beta |

## Risks to watch

| Risk | Mitigation |
|---|---|
| Video fails on restrictive networks (Egyptian mobile carriers, university and office Wi-Fi) | TURN/TLS on port 443. Test from Vodafone, Orange, e& and WE before the beta |
| One server is a single point of failure, and there are no backups yet | Decide T11 before beta invites. Uptime monitor |
| Few partners at off-peak hours | Beta invites focused on peak hours. Watch match rate per time slot |
| Minors in 1:1 video with adults (accepted risk) | Report & block in one click, auto-suspend threshold, admin review |
| Better Auth migration touches every user query | Do it first, behind the existing tests |
| Screen share with strangers | Opt-in only, report covers it |
