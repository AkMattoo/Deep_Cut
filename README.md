# Deep Cut

A daily golf word game. Each hole gives you a category, like "name a cheese". Every answer is a shot: obvious answers are mishits, rare ones fly pure. Same nine holes for everyone each day.

**Play:** open `index.html` from a web server, or visit the GitHub Pages site for this repo.

## What's in it
- 3D course (three.js) with sloped terrain, bunkers, water, wind and real ball roll
- Clubs, aim, lies and penalties; putts break on the slopes
- Swing timing meter, hole twists, practice hole
- Two-person commentary booth with captions (uses the browser's voices on the open web)
- Scorecard image to share

## Files
- `index.html` — the whole game
- `assets/` — grass and sand textures (ambientCG, CC0) and HDR skies stored as RGBE PNGs (ambientCG, CC0)

## Not yet on the open web
The shared leaderboard, crowd-based rarity, the Claude rules official and live players need a backend. The plan is Supabase for those.
