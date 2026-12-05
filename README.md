# Nonni Slots

A free, static slot machine game: nothing to buy, no logins, no pop-ups. Progress is saved in the player's browser.
The whole site is about 60 KB with no frameworks and no images (symbols are emoji, sounds are generated in the browser),
so it loads quickly on a slow connection. After the first visit it opens from the browser's offline cache.

## Files

| File | What it is |
|---|---|
| `index.html` | The page |
| `css/style.css` | Layout and look (colours come from the active skin) |
| `js/config.js` | **Edit this one**: payout scale, starting coins, bet sizes, bonus timing |
| `js/skins.js` | Themes. Add a block to add a theme |
| `js/engine.js` | Odds and payouts (shared by every skin) |
| `js/game.js` | Game play, saving, bonuses, dialogs |
| `js/sound.js` | Synthesized sound effects |
| `sw.js` | Offline cache. Bump `VERSION` whenever you change a file |
| `privacy.html` | Privacy page |
| `tools/simulate.js` | Checks the payout rate after you change the odds |

## Run it locally

```
cd slots
python3 -m http.server 8000
# open http://localhost:8000
```

## Host it for free

Any static host works. Two easy options:

- **Cloudflare Pages**: create a project, choose "Direct upload", and drag in the `slots` folder.
- **GitHub Pages**: push the folder to a repo, then turn on Pages (Settings → Pages → deploy from branch).

The live site is on GitHub Pages at nonnislots.com (domain registered at Porkbun).

## Add a theme

Copy a block in `js/skins.js`, give it a new `id` and `name`, and change the colours and symbols. It appears in the 🎨 Theme menu automatically.
Coins, level and odds are shared, so switching themes never changes anyone's balance.

Symbols can be emoji (no download) or image files: `icon: 'img/space/rocket.webp'`. Keep images small (~10–20 KB each, WebP).
If you add images, list them in `sw.js` → `FILES` so they work offline.

## Odds

`payoutScale` in `js/config.js` multiplies every payout: 1.0 returns about 96% of coins bet over the long run, and 1.05 (the current setting) about 101%. About 37% of spins win something, free spins trigger about once every 110 spins,
and a 10×-bet win comes about once every 60 spins. On top of that are the hourly gift, level-up rewards and refills, so nobody gets stuck.
If you change `engine.js`, rerun the check:

```
node tools/simulate.js 2000000
```

## Saving

State lives in `localStorage` under `nonniSlots.v1`, with a cookie as a fallback. Progress saved under the old `luckyParlor.v1` key is copied over automatically.
localStorage is used instead of a cookie because cookies are sent to the server on every request and are limited to 4 KB.
Progress is saved per browser: if they switch from the iPad to the laptop, they start fresh there.
"Start over" in the footer resets it.
