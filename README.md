# Golf Bet Engine

Side games calculator for golf groups. Track skins, Nassau, wolf, and 4 more game types with real-time payouts.

## Features
- 7 game types (Skins, Nassau, Wolf, BBB, Stableford, Vegas, Best Ball)
- Junk bets (Greenies, Sandies, Barkies)
- One-tap scoring with sound effects and animations
- Dark/Light mode, large text accessibility
- Course database with search
- GolfGenius integration (event import + score sync)
- Share card for group chats
- Round history
- Works offline as PWA

## Deploy
Drop this folder on [Netlify](https://app.netlify.com/drop) or run `npx vercel` for instant deploy.

## Files
- `index.html` — The app (single file, no build step)
- `landing.html` — Marketing landing page
- `manifest.json` — PWA manifest
- `sw.js` — Service worker for offline support
- `icons/` — App icons (192, 512, maskable)
