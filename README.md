# Golf Bet Engine

Side games calculator for golf groups. Track skins, Nassau, wolf, and 4 more game types with real-time payouts.

**Live:** https://golf-bet-engine.vercel.app

## Features

- 7 game types (Skins, Nassau, Wolf, BBB, Stableford, Vegas, Best Ball)
- Junk bets (Greenies, Sandies, Barkies)
- One-tap scoring with sound effects and animations
- Dark/Light mode, large text accessibility
- Course database with search
- GolfGenius integration (event import + live score sync)
- Team configuration for 2v2 games (Vegas, Best Ball)
- Expandable payout breakdowns with hole-level detail per player
- "By Player" and "By Game" payout views
- Skins carryover toggle (on/off for tied holes)
- GG vs manual score source tracking with conflict resolution
- Share card for group chats
- Round history
- Works offline as PWA

## GolfGenius Integration

The app connects to GolfGenius via a proxy API layer (`api/gg/`). Enter a GGID code to:

1. **Look up an event** — fetches roster, courses, and rounds
2. **Import players** — select 2–8 players from the roster
3. **Sync scores** — pull live scores from the GolfGenius tee sheet

### What gets pulled from the tee sheet on import

- **Player tee assignments** — par values and tee name come from each player's assigned tee (e.g. "White - Men"), not the first tee on the course
- **Course handicap** — the `course_handicap` field (adjusted for slope/rating) is used for net scoring, not the raw `handicap_index`
- **Hole handicap allocation** — stroke index per hole from the assigned tee

### Score Source Tracking

When GolfGenius sync is active, each score is tagged with its source:

- **Blue scores** — imported from GolfGenius (shown as `#5B9BF5` on the scorecard and score input)
- **Green scores** — entered manually by the user (standard score-vs-par coloring)
- **"GG" badge** — appears next to the player name on the score input card for GG-sourced holes
- **Conflict resolution** — if a manually entered score differs from a subsequent GG import for the same player/hole, a modal appears letting the user choose "Keep Manual" or "Use GG"

### API Endpoints

| Endpoint | Description |
|---|---|
| `GET /api/gg/events?ggid=CODE` | Look up event by GGID |
| `GET /api/gg/event/:id/roster` | Player roster (paginated) |
| `GET /api/gg/event/:id/courses` | Course info with all tees |
| `GET /api/gg/event/:id/rounds` | Round list |
| `GET /api/gg/event/:id/round/:rid/tee-sheet` | Tee sheet with scores, per-player tee/par/handicap data |

## Team Games (Vegas, Best Ball)

When 3+ players are selected and Vegas or Best Ball is enabled, a **Teams** card appears on the setup screen. It shows:

- Team A and Team B with player names
- 3 quick-swap buttons covering all possible 2v2 pairings (when 4 players)
- Teams are passed into the scoring engine so pairings are respected in calculations

## Skins Carryover Toggle

When Skins is selected in the Pick Games list, a **"Carryover on ties"** toggle appears below it:

- **On (default)** — tied holes accumulate carry; the next outright winner collects all carried skins
- **Off** — tied holes are simply discarded; each hole is worth exactly 1 skin with no accumulation

The toggle state (`skinsCarry`) is passed to `calcSkins` as the `doCarry` parameter.

## Payout Details

### By Player View (default)

On the **Pay** tab, tapping a player row expands it to show:

- Each active game with its net $ contribution
- **Hole-level detail** beneath each game:
  - **Skins**: "Birdie on #4 (2 skins)", "Par on #8 (1 skin)"
  - **Nassau**: "Won Front 9", "Won Back 9", "Won Overall"
  - **Wolf**: "Wolf on #1 — won", "Wolf on #5 — lost", "Wolf on #9 — push"
  - **Bingo Bango Bongo**: "2 pts on #4", "1 pt on #9"
  - **Stableford**: "3 pts on #4 (Birdie)", "2 pts on #7 (Par)"
  - **Best Ball**: "Team won #3, #7, #12"
- Junk bets shown separately if active

### By Game View

Toggle to **"By Game"** at the top of the Pay tab to see one card per active game:

- Each card lists all players sorted by net $ for that game
- Hole-level detail is shown inline under each player
- Useful for reviewing a single game's outcomes across the whole group

## Scoring Engine — Calc Function Return Shapes

All calc functions return per-player objects. Below are the fields returned by each:

| Function | Fields | Hole Detail |
|---|---|---|
| `calcSkins` | `won`, `net`, `holes[]` | `{ h, carry, label }` — hole index, skins value (1+carry), score label (e.g. "Birdie") |
| `calcNassau` | `net`, `segs[]` | `{ name, won }` — segment name ("Front 9"/"Back 9"/"Overall"), whether player won it |
| `calcWolf` | `wh`, `net`, `wolfHoles[]` | `{ h, won }` — hole index, `true`/`false`/`null` (won/lost/push) |
| `calcBBB` | `pts`, `net`, `holeDetail[]` | `{ h, pts }` — hole index, points earned (1 or 2) |
| `calcStableford` | `pts`, `net`, `holeDetail[]` | `{ h, pts, label }` — hole index, Stableford points, score label |
| `calcBestBall` | `hw`, `net`, `tm`, `holesWon[]` | Array of hole indices the team won |
| `calcVegas` | `net`, `tm` | (no hole detail — 2-digit number diff per hole) |

### calcSkins Parameters

```
calcSkins(scores, playerCount, handicaps, stake, useHandicap, pars, doCarry)
```

- `pars` — array of 18 par values, used to generate score labels (e.g. "Birdie", "Eagle")
- `doCarry` — `true` (default) to accumulate skins on ties, `false` to reset carry to 0

## Local Development

```bash
cd GolfBetEngine
npx vercel dev --listen 3000
```

Requires a `.env` file with GolfGenius API credentials (see `.env` for format).

## Deploy

```bash
cd GolfBetEngine
vercel --prod
```

Production URL: https://golf-bet-engine.vercel.app

## Files

- `index.html` — The app (single file, no build step)
- `landing.html` — Marketing landing page
- `manifest.json` — PWA manifest
- `sw.js` — Service worker for offline support
- `icons/` — App icons (192, 512, maskable)
- `api/gg/` — Vercel serverless functions proxying GolfGenius API v2
- `api/_lib/gg.js` — Shared GolfGenius fetch helper with auth

## State Variables

Key React state in `GolfBetEngine()`:

| State | Type | Description |
|---|---|---|
| `skinsCarry` | `boolean` | Skins carryover on/off (default `true`) |
| `payView` | `"player" \| "game"` | Pay tab view mode |
| `ggScoreSource` | `string[][]` | Per-player per-hole source: `"gg"`, `"manual"`, or `null` |
| `ggConflict` | `object \| null` | Active conflict: `{ pi, hole, manual, gg }` |
| `expandedPay` | `number \| null` | Index of expanded player in By Player pay view |

## Changelog

### March 4, 2026 — Payout Details, By Game View, Skins Carryover, GG Score Tracking

**Hole-level payout detail**
- All calc functions (`calcSkins`, `calcNassau`, `calcWolf`, `calcBBB`, `calcStableford`, `calcBestBall`) now return hole-level arrays showing exactly which holes/events were won
- Expanded player view in the Pay tab shows these details under each game line (e.g. "Birdie on #4 (2 skins)")

**By Game view**
- New toggle at top of Pay tab: "By Player" (existing) vs "By Game" (new)
- By Game shows one card per active game, listing all players with their hole-level results sorted by net

**Skins carryover toggle**
- New inline toggle beneath the Skins game row on the setup page
- When off, tied holes don't accumulate — each skin is worth exactly 1
- `calcSkins` accepts new `doCarry` parameter (`true`/`false`)
- `calcSkins` also now accepts `pars` to generate human-readable score labels

**GolfGenius score source tracking**
- New `ggScoreSource` state tracks whether each score came from GG or manual entry
- Scorecard tab shows blue (`#5B9BF5`) for GG-imported scores, normal colors for manual
- Score input cards show a "GG" badge next to player name for GG-sourced holes
- Score label uses blue color for GG-sourced scores

**GG score conflict resolution**
- When GG sync imports a score that differs from a manually entered score, a modal dialog appears
- Shows both values side-by-side (Manual in green, GG in blue) with player name and hole number
- User picks "Keep Manual" or "Use GG" to resolve

### Earlier — March 4, 2026

- **Per-player tee assignments**: Import now fetches the tee sheet to use each player's actual assigned tee for par values, tee name display, and hole handicap data instead of defaulting to the first tee on the course
- **Course handicap for scoring**: Net score calculations now use the GolfGenius `course_handicap` (slope/rating adjusted) rather than the raw `handicap_index`
- **Tee sheet API enhanced**: `/tee-sheet` endpoint now returns `handicap` (stroke index array) per player from their assigned tee's `hole_data`
- **Team configuration UI**: New Teams card on setup screen for configuring 2v2 pairings when Vegas or Best Ball is selected, with quick-swap buttons for all 3 possible team combos
- **Scoring engine team support**: `calcVegas` and `calcBestBall` now accept a `teams` parameter instead of hardcoding player indices 0,1 vs 2,3
- **Expandable payout details**: Player rows on the Total Payouts tab are now tappable, expanding to show a per-game breakdown of the total
