# Elk Leaf Arcade

The home of Elk Leaf Arcade at [elkleafarcade.com](https://elkleafarcade.com): a menu of games that run in the browser.

## Games

| Game | Address | Folder |
|---|---|---|
| Take Care of Your Pet | elkleafarcade.com/pet/ | `pet/` |
| Elven Hunter Deluxe | elkleafarcade.com/elven-hunter/ | `elven-hunter/` |
| Elven Hunter Classic | elkleafarcade.com/elven-hunter-classic/ | `elven-hunter-classic/` |
| Cluck Patrol | elkleafarcade.com/cluck-patrol/ | `cluck-patrol/` |
| Acorn Run | elkleafarcade.com/acorn-run/ | `acorn-run/` |
| Build a House | elkleafarcade.com/build-a-house/ | `build-a-house/` |
| Flick Archery | elkleafarcade.com/flick-archery/ | `flick-archery/` |
| Log Cabin Farm | elkleafarcade.com/log-cabin-farm/ | `log-cabin-farm/` |

**Take Care of Your Pet** is a 3D pet care game. Feed, pet and train your pets, explore a big city, walk into shops, visit the vet, go down forest trails, and make friends with woodland animals.

**Elven Hunter Deluxe** is the 3D Elven Hunter, an open-world forest adventure: fight spiders, snakes, wasps and mushroom grumps, free your kin from their cocoons, call up the Stone Warden and face the dragon on his crag. Heal at the Fairy Fountain and ask the Grand Fairy for a blessing, go fly fishing, and adopt a kitty for your farm who guards the house and purrs when you bring it a fish. It has its own README in `elven-hunter/`. Edit its files in `elven-hunter/src/`, then run `node tools/build.mjs` inside `elven-hunter/` to rebuild its `index.html`.

**Elven Hunter Classic** is the original 2D side-scrolling Elven Hunter: cut your kin out of the spider-silk cocoons they hang in so they join your company, fight spiders, wasps (and their paper nests) and snakes, face the Corrupted Treant, the Great Serpent and the Spider Queen, level up, spend skill points and buy gear at the tavern between levels, and go deeper into a wood that never ends. Everything, including its pictures, is inside `elven-hunter-classic/index.html`. Its saves use different keys from the 3D game, so the two never overwrite each other.

**Cluck Patrol** is a 2D platformer: hop across five tropical levels as a chicken and stomp or egg every raccoon and fox before the clock runs out. Palm Beach is the original island; clearing a level unlocks the next: Coconut Cove (drifting ledges over wide water), Sunset Cliffs (lifts up to the cliff tops), Moonlit Lagoon (cracked ledges that crumble under you) and Fox Den Peak (all of it at once). Pick any unlocked level on the title screen. Pick Easy, Medium or Hard (more lives and time on the easier ones), throw eggs with X or the EGG button, and grab floating hearts for an extra life. Everything, including its pictures, is inside `cluck-patrol/index.html`.

**Acorn Run** is an endless runner: race a squirrel across floating islands, backflip over wide gaps, throw acorns to break crates and knock out grumpy skunks, and say hi to the friendly skunks in hats. It runs straight from `acorn-run/` with no build step. To make a single self-contained HTML file instead, run `python3 tools/build.py` inside `acorn-run/`.

**Build a House** is a 3D block-building game: place blocks, craft new materials from real-life recipes, open and close doors, and dress up your builder. It has its own README in `build-a-house/`.

**Flick Archery** is a pass-the-phone archery game for 1 to 6 players. Flick up to shoot: flick speed sets the power, the flick's angle aims, and a curved swipe bends the arrow against the wind. Three rounds (15 m calm, 25 m breezy, 35 m gusty with a moving target), everyone gets the same wind, and the highest accuracy wins. Everything is inside `flick-archery/index.html`.

**Log Cabin Farm** is a 2D farm game, made from a young designer's notes. Ride the tractor over the field to plow it, tap plowed dirt to plant, tap your crops to water them (each stage needs water), and tap ripe crops to pick them. The tractor runs on fuel that costs coins: starting the engine burns 10 fuel and driving burns more, so it pays to plow many squares in one trip (fill up at the pump by the cabin, or buy a fuel can at the market). Picked squares go hard and must be plowed again, and every harvest tires the soil (the dots on each square): tired soil grows slowly and gives less, worn-out soil grows nothing. Hook up the spreader and drive compost onto tired squares to make them rich again (rich soil gives a bonus crop). You start with one seed each of corn, wheat, pumpkin and carrot, 10 coins and 60 fuel; sell your crops at the market stand to buy seed packets, compost and fuel. Spend too much and you can lose: when you have nothing to sell, nothing growing, and not enough coins for the seeds, fuel or compost you'd need to grow again, the farm closes and shows how you did (coins earned, crops picked, fuel bought, and your best farm). Starting a new farm keeps your cat. In the log cabin you name your farm cat, stroke it to pet it and tap the food bag to feed it. Everything is inside `log-cabin-farm/index.html`.

## Play locally

Start a small web server in this folder (for example `python3 -m http.server`) and open http://localhost:8000. You can also open `pet/index.html` directly to play the pet game.

## What's in here

| File | What it is |
|---|---|
| `index.html` | The arcade menu page |
| `turns/index.html` | The turn timer page (elkleafarcade.com/turns/): players, time limits, pause, skip and the grown-up PIN |
| `turns.js` | The turn timer itself, loaded by every page and game: timer bubble, chimes, sending players home and the "pass it on" screen |
| `about/index.html` | The About page (elkleafarcade.com/about/), linked from the menu's footer |
| `site.css` | Shared look for the menu and About pages (colours, top bar, sky-and-pines header, cards) |
| `logo.webp`, `logo-360.webp` | The Elk Leaf Arcade logo, full size and small |
| `badge.webp` | The small arcade badge used as the "back to the arcade" button in Acorn Run, Build a House and the pet game (Cluck Patrol, Flick Archery and Elven Hunter carry an embedded copy so they stay single files) |
| `favicon.png`, `apple-touch-icon.png` | Browser tab and home-screen icons made from the logo |
| `og-image.jpg` | The picture shown when the site is shared in chats and social posts |
| `icon.svg` | The older elk leaf icon (Acorn Run's tab icon and the pet game's home-screen icon still use it) |
| `mascot.svg` | The older mascot drawing (no longer shown on the site) |
| `pet/index.html` | Take Care of Your Pet: page, styles and code |
| `pet/cover.jpg` | The game's picture on the arcade menu |
| `pet/manifest.webmanifest`, `pet/icon.svg` | Lets phones and tablets add the pet game to the home screen |
| `elven-hunter/` | Elven Hunter: built `index.html`, source in `src/`, build tools, tests and `cover.jpg` |
| `elven-hunter-classic/index.html` | Elven Hunter Classic: one self-contained page (art is embedded) |
| `elven-hunter-classic/cover.jpg` | Elven Hunter Classic's picture on the arcade menu |
| `cluck-patrol/index.html` | Cluck Patrol: one self-contained page (art is embedded) |
| `cluck-patrol/cover.jpg` | Cluck Patrol's picture on the arcade menu |
| `acorn-run/` | Acorn Run: `index.html`, code in `src/`, sprite atlas in `assets/`, original art sheet in `assets/source/`, optional bundler in `tools/` |
| `acorn-run/cover.jpg` | Acorn Run's picture on the arcade menu |
| `flick-archery/index.html` | Flick Archery: one self-contained page |
| `flick-archery/cover.jpg` | Flick Archery's picture on the arcade menu |
| `log-cabin-farm/index.html` | Log Cabin Farm: one self-contained page (all art is drawn in code) |
| `log-cabin-farm/cover.jpg` | Log Cabin Farm's picture on the arcade menu |
| `build-a-house/` | Build a House: `index.html`, styles in `css/`, code in `js/`, and `cover.jpg` |
| `netlify.toml` | Netlify hosting settings (no build step) |

## Adding a game

Upload new games into their own folder, not the top of the repo, or they will replace the menu page.

1. Put the game in its own folder, for example `newgame/index.html`.
2. Add a card for it in the `games` section of `index.html` (copy the pet game card).
3. Add a link back to the menu in the game, using the arcade badge as its picture: `<a href="../" aria-label="Back to Elk Leaf Arcade"><img src="../badge.webp" width="52" height="52" alt=""></a>`. Put it in a corner the game's own controls and score don't use.

## Turn timer

Players share one device fairly: on the Turn timer page each player gets a nickname and a time limit. A timer bubble shows whose turn it is on every page and in every game (drag it if it's in the way). With one minute left a soft chime plays; when time runs out a loud chime rings, the game gets a few seconds to save, and the player is sent back to the home screen, which asks them to pass the device to the next player. Games stay locked until the next player taps to start. An optional 4-digit grown-up PIN protects pause, extra time, skipping, ending the timer and changing players. If a grown-up forgets the PIN, "Forgot the PIN?" in the PIN box asks a 90s fill-in-the-blank ("___ ___ baby"); the right answer removes it (only the answer's SHA-256 hash is in `turns/index.html`; to change it, put the hash of the new answer, uppercase with no spaces or punctuation, in `UNLOCK_HASH`). Everything is stored in the browser on that device.

New games need one line before `</body>` to join in: `<script src="../turns.js" data-game defer></script>`. Use `data-pos` (`top`, `bottom`, `top-left`, `top-right`, `bottom-left`, `bottom-right`), `data-offset` (pixels from that edge) and `data-narrow` (for example `top:90`, used on phones held upright) to keep the bubble clear of the game's own buttons.

## Hosting on Netlify

Connect this repository in Netlify ("Add new site" → "Import an existing project"). Leave the build command empty and the publish directory as `.`. Every push to `main` updates the live site. To use elkleafarcade.com, add it under the site's "Domain management" settings in Netlify.

## Notes

- The 3D engine (three.js r128) loads from cdnjs, with jsDelivr as a backup.
- Fonts load from Google Fonts.
- Game progress is saved in the browser's local storage on each device.
