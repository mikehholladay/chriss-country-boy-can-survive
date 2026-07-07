# Chris's Country Boy Can Survive 🍺🚙

A country-fried Pac-Man arcade game. You're Chris — a country boy in a lifted red Chevy Avalanche — tearing through a backwoods maze collecting beers while four girls in colored dresses chase you down.

**[▶ Play it here](https://mikehholladay.github.io/chriss-country-boy-can-survive/)** *(GitHub Pages)*

## How to Play

| | |
|---|---|
| **Drive** | Arrow keys or WASD — turns are buffered, press early and the truck turns at the next intersection |
| **Start** | Enter (or click) |
| **Pause** | P or Esc |
| **Mute** | M |

## The Game

- 🍺 **Beers** — collect every last one to clear the level (10 pts each). Watch them stack up in the truck bed.
- ⛽ **Fuel jugs** — hit TURBO. The girls run scared (blue dresses) — tag 'em for 200 → 400 → 800 → 1600 pts. Tagged girls turn into a pair of eyes and run home to regroup.
- 👧 **The girls** — four of them, each with her own personality: red chases you head-on, pink cuts off your escape route, cyan flanks, orange keeps her distance until she doesn't. They alternate between patrolling and hunting, just like the classic.
- 🚙 **Extra truck** at 10,000 points. High score saved locally.

## Tech

One self-contained `index.html` — no dependencies, no build step.

- HTML5 Canvas rendering (all sprites drawn in code, no image assets)
- Classic tile-to-tile Pac-Man movement with buffered turns
- Authentic ghost AI: scatter/chase mode scheduling, per-ghost targeting, frightened mode, eyes-return-home
- Web Audio API chiptune soundtrack and sound effects (no audio files)

## Run Locally

Open `index.html` in a browser, or serve the folder:

```powershell
.\serve.ps1   # serves on http://localhost:4177
```

---

*Made with Claude Code. The heavy bassline tracks perfectly with the arcade gameplay.* 🎶
