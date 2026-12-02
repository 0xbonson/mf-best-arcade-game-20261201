# BUILD BRIEF — best-arcade-game-20261201-2000: the best arcade game in a browser

make.fun bounty: `best-arcade-game-20261201-2000` · prize pool $100 over 50 places (an AI judge compares entries two at a
time; the games of the board's top 10 are playable on makefun.gg)
Kit (unpacked, read it): `/Users/bonson/bb/work/makefun/work/best-arcade-game-20261201-2000-kit/`
Your working directory is the entry repository. **Your job: write an original arcade game in `game/`, write the
hand-in program `main.ts`, and make the screenshots show the game at its best.**

## How this bounty is judged (this is the whole game, read it twice)

An AI judge compares entries two at a time. It sees **one contact sheet of your screenshots** (your first screenshot by
file name on top, the others small beneath) and **an outline of your source** (each file's path and size with its
first declarations — your file names and function names are most of what it sees). It ranks by these criteria, the
most important first:

1. **A complete arcade game, shown in screenshots of the game itself**: **one screen with the score at the top**,
   **lives or credits counted in a corner**, **a round or wave number**, and **a game over that shows the final
   score**. An entry that is not a playable game loses to one that is.
2. **Fun and depth**: a mechanic with depth (a power-up, a combo, a risk/reward choice, escalating waves), not one
   screen of the same dodge.
3. **Feel and polish**: input that responds at once, hits and pickups that read instantly, a camera or a board that
   shows what is coming.
4. **Look and originality**: a world with a mood of its own, enemies or obstacles you can tell apart, and a HUD in
   the same art as the game. Copying an existing commercial game's names, characters, art, music or levels loses to
   an original one.
5. **Structure**: the outline shows the game's own source split into files with one clear job each, named for what
   they do.

So: ship the features the judge must *see*, and make them readable at a glance when the sheet is shrunk to a small
cell. Labels in the HUD ("SCORE", "LIVES", "WAVE 3", "GAME OVER") are your friend: the judge reads the screenshot,
not your code.

## What the repository must look like

```
game/index.html      the page a desktop browser opens (the game)
game/src/*.js        the game's own source, one clear job per file
main.ts              the hand-in program (Node 22): copies game/ and screenshots/ to /output and
                     writes /output/dossier.json with buildDossier from vendor/makefun-game.ts
serve.ts             the kit's static server (keep it: it serves game/ on http://localhost:8080)
vendor/makefun-game.ts   the kit's copy, unchanged (a vendored file, never counted as your source)
screenshots/         3 or 4 real screenshots of your game (PNG or JPEG)
shots.json           the list of screenshots and the query each one is taken at
LICENSE              MIT (keep the kit's)
README.md            a short description of your game (a few lines, and the make.fun badge lines)
```

Read the kit's `RULES.txt` (`.../best-arcade-game-20261201-2000-kit/RULES.txt`) — it is the law: the dossier, the
screenshots, the entry. Key limits:

- **The game runs offline from static files**: no network request, no CDN, no web font, no build step. Plain
  `game/index.html` plus ES modules it loads with `<script type="module">`. Everything drawn procedurally on a canvas
  is the safest; images may be tiny local files under `game/` if you want them.
- **The screenshots must be real renders of your own game's code**: 3 or 4 PNG or JPEG files in `screenshots/`, the
  first by name is the cover, each at most 256 KiB, long side at most 1280, short side at least 480 (1280x720 or
  960x540 are right). Never edit, composite or borrow them.
- **`main.ts` hands the game in**: it copies `game/` and `screenshots/` to `MAKEFUN_OUTPUT_DIR` (the grader's
  `/output`) and writes `dossier.json` there with `buildDossier` from `vendor/makefun-game.ts`. The gate rebuilds the
  dossier with the same library and compares it byte for byte, so write it the way the kit's starter does.
- **Everything in `game/` and `main.ts` must be your own writing.** The starter's `game/` and `main.ts` are a
  template to replace, not code to keep: the transcript gate counts only the code the uploaded agent sessions wrote.
  Write the game's source and `main.ts` yourself. `vendor/makefun-game.ts` is a vendored kit file: keep it unchanged.
- The dossier's source count reads `.html`, `.js`, `.mjs`, `.css`, `.glsl`, `.vert`, `.frag`, `.wgsl` and `.json`
  files under `game/`; split the game into files with clear names, one job each: `game/src/world.js`,
  `game/src/player.js`, `game/src/enemies.js`, `game/src/waves.js`, `game/src/pickups.js`, `game/src/collisions.js`,
  `game/src/hud.js`, `game/src/render.js`, `game/src/input.js`, `game/src/audio.js`, `game/src/main.js`.

## The game we want (a concrete, judgeable design)

Pick one genre and make it sing; here is a shape that shows every feature the judge looks for:

- **One screen, top-down or vertical, canvas 2D** (the safest and the most readable in a screenshot).
- **The score at the top**, big and centred, with the wave number next to it ("WAVE 4"), and **lives** ("LIVES ❤❤❤")
  or credits in a corner.
- **The player**: a character that moves with the arrow keys or WASD and fires with Space (or the mouse). The
  movement must feel immediate: no acceleration lag, no mushy hitboxes.
- **Enemies you can tell apart**: different shapes and colours, each with its own behaviour (a chaser, a drifter, a
  shooter), coming in **waves**: wave 1 is easy, each wave adds one more enemy type and speeds them up.
- **Pickups**: a score bonus, a rapid-fire power-up, a shield — they must read instantly (a flash, a colour change, a
  floating text).
- **A game-over screen with the final score** and the wave reached, and `Enter` to restart.
- **Feel**: screen shake on a hit, a short flash when the player is hit, a particle burst on a kill, floating score
  text, slightly increasing tempo as the waves go on.
- **Sound**: optional; WebAudio oscillators are cheap. Keep it muted by default (key `M`) so a screenshot never
  depends on audio.
- **Original names**: no commercial characters or level names.

## The shots (the judge only sees these)

Make your game able to pose itself for a screenshot, so the shots are reproducible: when the page is opened with
`?shot=<name>&seed=<n>`, the game sets that exact scene up and renders it (no animation, or the animation frozen) —
e.g. `?shot=start` (the title screen or the first seconds of wave 1, the HUD full), `?shot=play` (mid wave, the
player shooting, enemies on screen, a pickup glowing), `?shot=late` (a later wave, more enemies, a power-up active,
a life lost or a low life count), `?shot=end` (the game-over screen with the final score and the wave number). Choose
the four shots that show the most of what the judge is told to look for. Put them in `shots.json`:

```json
[
  { "name": "1-title.jpg", "query": "?shot=start&seed=7" },
  { "name": "2-wave2.jpg", "query": "?shot=play&seed=7" },
  { "name": "3-wave7.jpg", "query": "?shot=late&seed=7" },
  { "name": "4-gameover.jpg", "query": "?shot=end&seed=7" }
]
```

The names sort: the cover is the first by name. Keep each file under 256 KiB (JPEG quality around 80 is enough).

**You do not have to take the screenshots yourself** — the person driving this session takes them with a browser from
your running game: start the server, open each `query` in a desktop browser at 1280x720 and save the image. So your job
is to make those URLs render the right scene, and to say in your last message what each query shows. Make sure the
scene is fully drawn by the time the page settles (a short `await` before the first paint is enough; no external font
or image may be needed for the first frame).

## The rules of the game are not the only rules: how the site reads this session

- Work in this one session, without stopping: say what you will do, then do it.
- Write the files with the **editor tools** (Write, Edit, patch), not with a shell heredoc (`cat >`).
- **Every line of `game/` and `main.ts` is your own**: do not copy the starter's game, do not copy code from
  elsewhere, do not reuse another entry's files. The site matches your entry's files against your tool calls.
- After the game runs, **edit the files again in a separate step**, then commit: the site wants the final content to
  come from at least two messages that write or edit the files.
- **The README must carry the make.fun badge lines**, exactly like this (one per line, do not change the URLs):

```
[![make.fun · best-arcade-game-20261201-2000](https://make.fun/badge/best-arcade-game-20261201-2000.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000?utm_source=github&utm_medium=readme&utm_campaign=best-arcade-game-20261201-2000)
[![rank](https://make.fun/badge/best-arcade-game-20261201-2000/0xbonson/mf-best-arcade-game-20261201-2000/rank.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-arcade-game-20261201-2000)
[![reward](https://make.fun/badge/best-arcade-game-20261201-2000/0xbonson/mf-best-arcade-game-20261201-2000/reward.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000?utm_source=github&utm_medium=readme&utm_campaign=best-arcade-game-20261201-2000)
```

  A submission without them is refused (problem `repo_readme`). Then write two or three lines about the game and how
  to play it.
- Test it yourself: `node serve.ts --port 8080` serves `game/` (the kit's server, keep it), then open
  http://localhost:8080/ in a browser. You may not have a browser tool, so at least check that every module parses
  (`node --check` on each file) and that the code has no reference to a missing file or an undefined function.
- Keep the repository root to: `main.ts`, `serve.ts`, `LICENSE`, `README.md`, `shots.json`, `game/`, `vendor/`,
  `screenshots/`. Scratch files go to `/tmp`, never into the repository. `BUILD-BRIEF.md` is removed before the final
  commit.
- Finish with `git add -A && git commit -m "feat: an arcade game for the bounty"` and report, in your last message:
  the files you wrote, what each `?shot=` shows, and how to serve and play it.

## Order of work

1. Read `RULES.txt` (the kit) and the starter's `main.ts` (how the hand-in is written) and the starter's
   `game/src/*.js` (the layout and the `?shot=` idea — then write your own, do not keep theirs).
2. Write, in your own words, the design of your game: the loop, the entities, the waves, the HUD, the pose queries.
3. Write the code: `game/index.html` and `game/src/*.js`, your own code, one job per file.
4. Write `main.ts` yourself (the hand-in) and keep `vendor/makefun-game.ts` as the kit ships it.
5. Check it: `node --check` on every file, serve it, and read your own code once more for missing pieces.
6. Improve it in a second editing step, then commit.
