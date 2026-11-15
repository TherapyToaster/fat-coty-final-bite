# Fat Coty: Final Bite — offline backup notes

- **Live URL:** https://fat-coty-final-bite.grok.me/
- **Backup path:** `/workspace/game-backups/final-bite/`
- **Captured:** Saturday, Nov 14, 2026, 11:11 PM America/New_York
- **Grok App Builder project id** (from the published HTML): `01a0c0bf-5a46-7372-86e9-48e12dc37a3d`
  - Same id as the published Feed Fat Coty build. Recorded as found.
- **How to play locally:** from this folder, run `python3 -m http.server` and open `http://127.0.0.1:8000/`.

## Capture status

- HTML, JS, CSS, brawl art (`atlas.png`, `truck.png`, three stage backgrounds), favicon, PWA icon, and web manifest were saved from the public site.
- Google Fonts (Lilita One and Nunito 600/700/800) were downloaded as woff2 and wired through `/fonts/fonts.css`. `index.original.html` is the verbatim live HTML.
- **No source maps.** Tried `/assets/index-D5ha7pCW.js.map`, `/assets/routes-Md_H9UfT.js.map`, and `/assets/styles-Duk3Ig6N.css.map` (all HTTP 404). No `sourceMappingURL` in the bundles. No `src-from-maps/` directory was created.
- **No audio files.** Sound is Web Audio API (square/saw/triangle tones plus noise). A bass line ticks every 0.24s while playing (`[55, 55, 82, 55, 49, 73, 55, 65]`).
- **Local test (this capture):** every referenced local asset returned HTTP 200. Headless Chrome showed the start modal over the street, canvas painted, `window.__finalBite.ready === true`, `loadError === null`, phase `start`, no console errors.

The start modal kicker still says “Bake & Rise” above the in-game title “Fat Coty / Final Bite.” Controls in the modal: WASD or arrows (up/down change lane); J punch, K kick, L bite (bite heals a little). Touch stick + buttons are also present. The build is single-player only.

## Online-only pieces

- `https://grok.com/grok-app-builder/extensions.js` — “Created with Grok / Remix” badge. Left as a remote URL. Not required to play.
- Framework `/_serverFn/` helper in `assets/index-D5ha7pCW.js` is unused by the game route. Best score is `localStorage["fatcoty-final-bite-best"]`.

## File list

| File | Size | Bytes |
|---|---:|---:|
| `__grok/icon-180.png` | 2.1 KiB | 2,100 |
| `__grok/manifest.webmanifest` | 308 B | 308 |
| `assets/index-D5ha7pCW.js` | 391.4 KiB | 400,842 |
| `assets/routes-Md_H9UfT.js` | 36.1 KiB | 36,931 |
| `assets/styles-Duk3Ig6N.css` | 30.3 KiB | 31,008 |
| `brawl/atlas.png` | 417.7 KiB | 427,741 |
| `brawl/bg-diner.jpg` | 86.8 KiB | 88,846 |
| `brawl/bg-lot.jpg` | 88.1 KiB | 90,223 |
| `brawl/bg-street.jpg` | 83.0 KiB | 85,012 |
| `brawl/truck.png` | 339.7 KiB | 347,857 |
| `favicon.svg` | 678 B | 678 |
| `fonts/1359262c-i7dPIFZ9Zz-WBtRtedDbYEF8RQ.woff2` | 10.4 KiB | 10,672 |
| `fonts/4857e6a1-XRXV3I6Li01BKofIOuaBXso.woff2` | 12.8 KiB | 13,096 |
| `fonts/5465e622-XRXV3I6Li01BKofIMeaBXso.woff2` | 20.3 KiB | 20,776 |
| `fonts/7d961a66-XRXV3I6Li01BKofIOOaBXso.woff2` | 28.2 KiB | 28,928 |
| `fonts/831197b2-i7dPIFZ9Zz-WBtRtedDbYE98RWq7.woff2` | 1.4 KiB | 1,384 |
| `fonts/9abf3bd2-XRXV3I6Li01BKofIO-aBXso.woff2` | 34.8 KiB | 35,588 |
| `fonts/ff573f56-XRXV3I6Li01BKofINeaB.woff2` | 38.2 KiB | 39,128 |
| `fonts/fonts.css` | 5.8 KiB | 5,956 |
| `index.html` | 12.2 KiB | 12,463 |
| `index.original.html` | 12.5 KiB | 12,761 |
| `og.jpg` | 166.1 KiB | 170,042 |
| `x-banner.jpg` | 77.3 KiB | 79,187 |
| **Total (23 files)** | **1.85 MiB** | **1,941,527** |

Art sizes: `brawl/atlas.png` is 512×896 (a 4×7 frame grid of 128×128 cells). Stage backgrounds are 1400×600 JPEGs. `truck.png` is 900×415 (the Therapy Toaster / prize vehicle).

## Code read (from `assets/routes-Md_H9UfT.js`)

Canvas 2D side-scrolling brawler. rAF loop in the game class; phases include `boot`, `start`, `intro`, `play`, `feast`, `dead`, `victory`.

### Stages

| # | name | bg key | width | waves | notes |
|---|---|---|---:|---|---|
| 1 | Crumb Street | `street` | 2800 | `[punk, punk]`, `[punk, butter]`, `[butter, punk, punk]` | |
| 2 | The Diner | `diner` | 2500 | `[punk, punk, butter]`, `[butter, punk, butter]` | |
| 3 | Toaster Lot | `lot` | 2200 | `[punk, butter, punk]` | `boss: true` — Therapy Toaster |

Clear a stage by finishing its waves and walking past `width - 150`. Clearing a non-boss stage awards 2,000 points and starts the next with a 1.15s intro. The lot boss is the toaster/truck; when it is defeated the player walks in and “eats” it (`feast` phase, chomp audio, then `victory` and **100,000** points).

### Combat constants

- Player HP 100. Walk-related constants include `g = 340` (also used as `bossMax`), `_ = 255`, `v = 0.85`.
- Punch: 14 dmg, reach 86, 0.32s, 20 score.
- Kick: 22 dmg, reach 124, 0.42s, 30 score.
- Bite: 42 dmg, reach 70, 0.48s, 50 score, **heals 12**, cooldown **6.2s**.
- Punk enemy: 42 HP, speed 155, 9 dmg, 300 score, attack cd 0.85s.
- Butter enemy: 98 HP, speed 78, 16 dmg, 700 score, attack cd 1.15s.
- Combo adds `8 * combo` to hit score; KO shows “TOASTED.” Player i-frames are 0.85s.

A debug hook is installed: `window.__finalBite` and `window.__controlsTest`.

`openStage()` begins with the no-op expression `d[e] ?? d[0],` (the stage table lookup is not assigned). Stage setup still works because later code reads `d[this.stageIndex]` directly. Worth a cleanup when source is available.

### Atlas slicing

`boot()` loads `/brawl/atlas.png`, `/brawl/truck.png`, `/brawl/bg-street.jpg`, `/brawl/bg-diner.jpg`, `/brawl/bg-lot.jpg` in parallel, then slices the atlas into 7 rows × 4 frames: `idle`, `walk`, `punch`, `kick`, `chomp`, `punk`, `butter`. Cell size is `floor(width/4)` × `floor(height/7)` — 128×128 for the current 512×896 atlas, which divides evenly.

## “Art failed to load”

**Where it is set:** `Game.boot()` catch in `assets/routes-Md_H9UfT.js`:

```js
this.loadError = e instanceof Error ? e.message : `Art failed to load`
```

The HUD renders `loadError` in an overlay, same idea as Feed Fat Coty.

**What actually throws:**

1. Helper `y(src)` loads an `Image` and rejects with `Error(src)` (the URL itself) on `onerror`, **or after a 12 second timeout**.
2. If any atlas slice function returns a falsy value, it `throw Error("atlas")`. The slicer `x()` itself always returns a 4-canvas array, or throws `Error("canvas")` if a 2D context cannot be created. So `"atlas"` is unlikely with the current code unless `x()` is changed to return null.
3. The fallback string `Art failed to load` is used only when the rejection is not an `Error` instance.

**What you would see on a real failure:** usually the path, e.g. `/brawl/atlas.png`, not the words “Art failed to load.” The phrase is the generic fallback / human-facing name for a boot art failure.

**Best guess at why this exists / when it would fire:** a missing background or atlas at publish time, a 12s timeout on a slow or stalled image, or a 2D context failure. The current public files all exist and slice cleanly (512×896 is an exact 4×7 of 128×128). In this local backup, art loaded and `loadError` was null.

---

*Backup is the published, minified build — not the Grok App Builder editable source.*
