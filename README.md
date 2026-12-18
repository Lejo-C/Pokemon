# Pokémon Escape

A 15-page browser escape game with a Pokémon theme. Each page is one self-contained HTML file with its CSS and JS inside. Each page is full screen: the top bar sits at the top and the game fills the rest of the window. There is no boxed frame and no page scroll.

On bug pages the player must find and fix the bugs **in the live page CSS/HTML from DevTools** to move forward. Page 1 has its 2 bugs. Pages 2–15 have no bugs yet: all 15 game pages are now built, so the bugs for Pages 2–15 come next.

## Files

| File | Page | Status |
| --- | --- | --- |
| `index.html` | Page 1 — The Late Trainer | Done (2 bugs) |
| `page2.html` | Page 2 — Viridian Forest: Trial by Swarm | Done (no bugs yet) |
| `page3.html` | Page 3 — Pewter City: Breaking the Rock | Done (no bugs yet) |
| `page4.html` | Page 4 — Mt. Moon: Light the Altar | Done (no bugs yet) |
| `page5.html` | Page 5 — Cerulean Gym: Current Bank Shot | Done (no bugs yet) |
| `page6.html` | Page 6 — Vermilion Harbor: Save the Cargo | Done (no bugs yet) |
| `page7.html` | Page 7 — Vermilion Gym: Agility Overdrive | Done (no bugs yet) |
| `page8.html` | Page 8 — Lavender Town: Tune the Silph Scope | Done (no bugs yet) |
| `page9.html` | Page 9 — Celadon City: Behind the Poster | Done (no bugs yet) |
| `page10.html` | Page 10 — Saffron City: Hack the Warp Matrix | Done (no bugs yet) |
| `page11.html` | Page 11 — Saffron Gym: Break Sabrina's Focus | Done (no bugs yet) |
| `page12.html` | Page 12 — Cinnabar Island: Meltdown Path | Done (no bugs yet) |
| `page13.html` | Page 13 — Viridian Gym: Expose Giovanni | Done (no bugs yet) |
| `page14.html` | Page 14 — Indigo Plateau: Beat Blue | Done (no bugs yet) |
| `page15.html` | Page 15 — Cerulean Cave: Stabilize Mewtwo | Done (no bugs yet) |
| `assets/` | Images and fonts used by the pages | Shared |
| `README.md` | This file | — |

## How to run

Open `index.html` in any modern browser. No server or install is needed.

## How to fix bugs (browser console)

There is no bug editor on the page and no game command to type. The player opens DevTools and edits the real page CSS and HTML directly:

1. Press **F12** (or right-click → **Inspect**) and open the **Elements** tab.
2. Find the buggy CSS rule or HTML element on Page 1: `<style id="curtainCss">` or `#arena`.
3. Edit the value or code in place:
   - In the **Styles** pane, double-click the CSS value and type the fixed value.
   - In the **Elements** pane, double-click the `<style>` text or the element attribute and edit it.
   - Or, in the **Console** tab, change the live DOM directly, for example:
     ```js
     document.getElementById('curtainCss').textContent = '.curtain.open { transform: scaleX(0.05); }'
     document.getElementById('arena').setAttribute('tabindex', '0')
     ```
4. The page watches its own live CSS and HTML. When an edit makes the section work, the console prints a green **✔** message and the game moves on. If not, the console prints a yellow **✖** message that says what is still wrong.

DevTools has its own console commands (it is not part of the game). The game itself adds no commands: `window.game` does not exist.

## Bug list

How a bug is stored: the bug is part of the page itself, not a copy in the JS. On Page 1 the curtain rule sits in `<style id="curtainCss">` near the end of `index.html`, and the arena bug sits on the real `#arena` element. The page JS has no stored bug text, no `bugCode` object, and no comments that name the bugs. The page checks the live DOM and reacts to the player's edits by itself.

Pages 2–15 currently have **no bugs**. Bugs for Pages 2–15 will be added next and listed here with the exact lines and full code blocks.

### Page 1 — The Late Trainer (`index.html`)

| # | Where | Exact line in `index.html` | Bug | Fix | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | Bedroom — curtain CSS | Line 1016 (inside the block on lines 1015–1017) | `.curtain.open { transform: scaleX(0,05); }` uses a comma as the decimal mark. CSS ignores the value, so the curtain never opens and Ash keeps sleeping. | Change `0,05` to `0.05` on line 1016. | The curtains slide open, Ash wakes up and runs to the licence area. |
| 2 | Oak's lab — dodge arena HTML | Line 976 (first line of the `#arena` block on lines 976–1010) | `<div id="arena" onkeydown="moveAsh(event)">` has no `tabindex`. A plain `div` cannot take keyboard focus, so the arrow keys never reach `moveAsh`. | Add `tabindex="0"` to the `#arena` div on line 976. | The arena can take focus. The player moves Ash with the arrow keys and dodges 3 thunder bolts in a row. |

### Exact bug locations and full code blocks (`index.html`)

Line numbers match the current `index.html` (1389 lines). To see them in DevTools, open the **Sources** tab and open `index.html`, or open `view-source:` in a new tab.

**Bug 1 — lines 1015–1017** (the bug is on line 1016):

```html
1015: <style id="curtainCss">
1016: .curtain.open { transform: scaleX(0,05); }
1017: </style>
```

What to change: on line 1016, replace the comma with a dot. The fixed line is:

```css
.curtain.open { transform: scaleX(0.05); }
```

**Bug 2 — lines 976–1010** (the bug is on line 976, the opening tag of the `#arena` block):

```html
976:       <div id="arena" class="arena" onkeydown="moveAsh(event)">
977:         <div class="night-sky" aria-hidden="true"></div>
978:         <div class="moon" aria-hidden="true"></div>
979:         <div class="far-hills" aria-hidden="true"></div>
980:         <div class="battle-ground" aria-hidden="true"></div>
981:
982:         <img src="assets/pikachu.gif" alt="Pikachu" class="arena-pika" id="arenaPika">
983:         <div id="strikeZone" class="strike-zone" aria-hidden="true"></div>
984:         <div id="bolt" class="bolt" aria-hidden="true"></div>
985:         <div id="arenaAsh" class="arena-ash">
986:           <span class="ash-burst" aria-hidden="true"></span>
987:           <img src="assets/ash.png" alt="Ash">
988:         </div>
989:
990:         <div id="startCount" class="start-count" aria-hidden="true"></div>
991:
992:         <div id="retryScreen" class="overlay-screen">
993:           <div class="overlay-card retry-card">
994:             <div class="retry-icon" aria-hidden="true">⚡</div>
995:             <h3>ZAPPED!</h3>
996:             <p id="retryMsg">Pikachu's thunder got Ash!</p>
997:             <button id="retryBtn" class="btn primary" type="button">Try Again</button>
998:           </div>
999:         </div>
1000:
1001:         <div id="winScreen" class="overlay-screen">
1002:           <div class="overlay-card win-card">
1003:             <div class="win-burst" aria-hidden="true"></div>
1004:             <img src="assets/pikachu.gif" alt="Pikachu" class="win-pika">
1005:             <h3>GOTCHA!</h3>
1006:             <p>Pikachu joined Ash!</p>
1007:             <a class="btn primary next-btn" href="page2.html">Next Page ▶</a>
1008:           </div>
1009:         </div>
1010:       </div>
```

What to change: on line 976, add `tabindex="0"` before the closing `>`. The fixed line is:

```html
<div id="arena" class="arena" onkeydown="moveAsh(event)" tabindex="0">
```

Console fix for Bug 1 (change the live CSS from the Console tab):

```js
document.getElementById('curtainCss').textContent = '.curtain.open { transform: scaleX(0.05); }'
```

Console fix for Bug 2 (change the live HTML from the Console tab):

```js
document.getElementById('arena').setAttribute('tabindex', '0')
```

Both fixes also work from the Elements tab, because the page watches the real CSS and HTML.

Page 1 flow:

1. **Bedroom:** the curtains are closed and Ash is asleep in the dark. Click the curtain — it does not move. Open DevTools and fix Bug #1 in the live CSS.
2. **Wake up:** the curtains slide open, sunlight fills the room, Ash wakes up and runs off to the licence area.
3. **Oak's lab:** all Poké Ball slots are empty. Oak gives Ash a stubborn Pikachu. Pikachu zaps Ash — the lightning hits Ash only — then the dodge arena opens.
4. **Dodge:** Pikachu's thunder always aims at Ash's current spot. If Ash stays still, the bolt hits. The player must fix Bug #2 in the live HTML so the arrow keys work, then move Ash out of the yellow strike circle before the bolt lands. A hit zaps Ash only and resets the dodge streak to 0. Dodge 3 bolts in a row to catch Pikachu.
5. **Win:** the **Next Page ▶** button links to `page2.html`.

### Page 2 — Viridian Forest: Trial by Swarm (`page2.html`)

No bugs yet.

**Theme:** Daylight Canopy & Woodcraft — deep moss greens, dappled sunlight shafts, carved timber sign and top bar, fern borders, and hand-drawn botanical paper cards (double border, dashed inner frame, leaf corner).

**Game:** Cursor-Shield Survival ("Protect Pikachu") — Pikachu stays pinned on a carved stump in the clearing while angry Beedrill stingers dive in from every edge of the forest. The mouse cursor is Ash's jacket shield: move it to intercept each dive before the stinger reaches Pikachu.

**Escape trigger:** keep Pikachu's trust bar above zero for 25 seconds. The swarm calms, the forest exit opens with warm light between the trees, and the win card appears.

Game numbers (top of the script in `page2.html`):

| Rule | Value |
| --- | --- |
| Survive time | 25 s (`DURATION = 25000`) |
| Trust bar | starts at 100%. A hit costs 20%. 5 hits reach 0% and lose the round. The bar turns amber below 70% and red below 40%. |
| Stinger warning | a pulsing yellow ring shows at the field edge for 0.46 s, then the Beedrill dives at Pikachu |
| Dive speed | 300 px/s at the start, rising to 520 px/s at the end |
| Dive timing | a new stinger every 0.82 s at the start, down to every 0.43 s at the end |
| Shield | a 128 px round jacket shield centred on the mouse pointer. A stinger is blocked when its centre comes within 84 px of the shield centre. |
| Shield reach | the shield is only active after the first mouse move in the round. Touch drag also works. |

Page 2 flow:

1. **Intro in the clearing:** full-screen daylight forest with sun shafts, trunks, ferns, drifting motes and four Beedrill in the canopy. A carved timber sign reads "VIRIDIAN FOREST · TRIAL BY SWARM". Ash and Pikachu stand in the clearing. A botanical card plays 6 dialogue lines between Ash, Pikachu and Beedrill (they think Ash is after their honey tree). The last button is **Protect Pikachu ▶**.
2. **Protect Pikachu (Game):** the clearing turns into the game field. HUD cards across the top show **PIKACHU'S TRUST** (bar + %), **SWARM CALMS IN** (seconds left + progress bar) and **STINGERS BLOCKED**. The cursor is hidden and the round shield follows the mouse. A yellow warning ring appears at an edge; when the Beedrill dives, move the shield between it and Pikachu. A block shows a burst and "BLOCK!" and adds to the counter. A hit flashes Pikachu, shows "-20" and drops the trust bar by 20%.
3. **Lose:** when trust reaches 0%, the round stops and the **THE SWARM IS TOO ANGRY!** card appears with **Try Again**, which resets trust, timer and counters.
4. **Win:** after 25 s with trust above zero, no more stingers spawn, the remaining stingers vanish, the clearing calms and the exit light glows between the trees. After 1.2 s the **SWARM CALMED!** card shows trust left and stingers blocked. **Next Page ▶** links to `page3.html`.

### Page 3 — Pewter City: Breaking the Rock (`page3.html`)

No bugs yet.

**Theme:** Quarry Blueprint Schematic — slate charcoal background with granite slab patches and stone flecks, chalk-white blueprint grid, a dashed sheet frame with corner registration marks, a steel top bar with brass trim, blueprint cards with brass rivets, and brass pressure gauges.

**Game:** Pipe-Rotation Circuit ("Flood the Gym") — Electric moves bounce right off Brock's Onix. The player clicks straight and elbow pipe tiles on a 5×5 rooftop grid to link the water tank in the centre cell to all four overhead sprinklers in the corners at the same time.

**Escape trigger:** complete the leak-free water flow — all 4 sprinklers receive water and no watered pipe has an open end. The sprinklers spray, Onix is soaked, and the Boulder Badge key unlocks.

Game numbers (top of the script in `page3.html`):

| Rule | Value |
| --- | --- |
| Grid | 5 × 5 cells: 1 fixed tank hub in the centre (row 3, column 3), 4 fixed corner sprinklers, and 20 clickable pipe tiles (12 route pipes + 8 dry decoy pipes). |
| Turn | Click, tap, or press Enter/Space on a pipe tile to turn it 90° clockwise. Each turn adds 1 move. |
| Water flow | Water starts at the centre tank and enters a neighbour only when both touching sides have a pipe opening. |
| Leak | An open pipe side on a watered cell that does not meet a matching neighbour. The end pulses coral with a drip dot and lowers the pressure. |
| Pressure | `100 - 18 × leaks - 6 × (4 - sprinklers online)`, lowest 0%. The brass needle swings from the left (0%) to the right (100%). |
| Win | All 4 sprinklers online and 0 leaks (pressure is then 100%). |
| Scramble | Each round turns every pipe off its solved rotation: straights by 1 or 3 quarter turns, elbows by 1, 2 or 3 quarter turns. The solved layout is always reachable. |

Page 3 flow:

1. **Intro at the gym:** full-screen blueprint quarry with the "PEWTER CITY GYM · BREAKING THE ROCK" sign plate. Ash and Pikachu face Brock and his Onix. A blueprint dialogue card plays 6 lines between Ash, Brock and Pikachu (Electric moves bounce off Onix, so Ash plans to use the rooftop water tank and four old sprinklers). The last button is **Open Blueprint ▶**.
2. **Flood the Gym (Game):** the gym roof circuit appears in the centre, with the boss card on the left and brass instruments on the right. HUD cards show **SPRINKLERS ONLINE** (4 lamps + count), **LINE PRESSURE** (brass gauge and needle), **LEAKS**, **MOVES** and **BADGE KEY** (LOCKED). The first time the tank reaches a sprinkler its lamp turns on and its head fills with water. A leaking line shows coral borders, a bright drip dot on the open arm and a lower pressure. The boss card quote changes with the state of the circuit. **↻ Reset Pipes** scrambles a fresh puzzle and sets moves back to 0.
3. **Win:** when all 4 sprinklers are online and there are 0 leaks, the board glows blue, the four sprinklers spray inward, Onix shakes and glows in the water, the key strip flips to **UNLOCKED**, and the pressure needle sits at 100%. After 1.3 s the **BOULDER BADGE UNLOCKED!** card appears with moves, pressure and leaks. **Next Page ▶** links to `page4.html`.

### Page 4 — Mt. Moon: Light the Altar (`page4.html`)

No bugs yet.

**Theme:** Bioluminescent Underground Cavern — obsidian black walls, glowing crystal cyan seams and gems, dusty purple stalactite and stalagmite silhouettes, an obsidian top bar with a glowing cyan trim, and cave cards with a dashed lavender inner frame.

**Game:** Flashlight Hidden-Object Scavenger ("Light the Altar") — the cavern starts pitch black except for a tight round flashlight that follows the mouse (or finger). Sweeping the light past decoy ammonite fossils, sleeping Zubats and Team Rocket crates reveals the cave. Find the 5 glowing Moon Stones and drag each one onto the Clefairy ritual ring.

**Escape trigger:** place all 5 Moon Stones on the ring. The cavern flashes bright, the dark lifts, the tunnel to Cerulean opens, and the win card appears.

Game numbers (top of the script in `page4.html`):

| Rule | Value |
| --- | --- |
| Flashlight | round light centred on the pointer, radius `min(width, height) × 0.17`, kept between 84 px and 148 px. On touch screens, drag a finger to move the light. |
| Cavern items | 5 Moon Stones, 4 fossils, 4 Zubats and 3 Rocket crates, placed at fixed spots in percent of the cavern. |
| Decoys | Fossils, Zubats and crates cannot be picked up. Each tap bumps the decoy, shows a short message and adds 1 to **DECOYS TAPPED**. |
| Drag a stone | Press on a Moon Stone and drag it. A glowing copy of the stone follows the pointer and the flashlight follows too. |
| Drop test | The stone snaps onto the ring when it is dropped within 1.25 × the ring radius (about 125% of the ring) from the centre of the ring. Anywhere else, the stone returns to its spot. |
| Ring sockets | 5 sockets sit evenly around the ring. Each placed stone fills the next socket and lights 1 gem on the HUD. |
| Reset | **↻ Reset Hunt** removes all placed stones, clears the counters and turns the flashlight back on. There is no time limit and no lose state. |

Page 4 flow:

1. **Intro in the cavern:** full-screen obsidian cave with glowing crystal clusters, purple stalactites, and the "MT. MOON CAVERN · LIGHT THE ALTAR" crystal sign. Ash and Pikachu stand with a Clefairy, and a Zubat flits near the roof. A cave card plays 6 lines between Ash, Clefairy and Pikachu (the Moon Stones are lost in the dark, and Team Rocket crates and Zubats are in the way). The last button is **Take the Flashlight ▶**.
2. **Light the Altar (Game):** the cavern goes dark except for the flashlight circle. The HUD shows **MOON STONES** (5 gems + 0 / 5), **DECOYS TAPPED** and **↻ Reset Hunt**. The Clefairy ritual ring glows faintly above the dark in the lower middle, and it brightens when the light comes near. Tapping a decoy bumps it and shows a message. Dragging a Moon Stone onto the ring fills the next socket, hops Clefairy and pulses the ring. The hint pill at the bottom shows the current message.
3. **Win:** when the 5th stone lands, the cavern flashes bright cyan-white, the dark fades away, the tunnel to Cerulean glows at the back of the cave, and the ring is full. After 1.9 s the **THE ALTAR AWAKENS!** card appears with Moon Stones 5 / 5 and decoys tapped. **Next Page ▶** links to `page5.html`.

### Page 5 — Cerulean Gym: Current Bank Shot (`page5.html`)

No bugs yet.

**Theme:** Aquatic Pool & Lane Lines — crisp aqua blue water, white foam pool border and accents, five roped lane lines with red, white, blue and yellow floats, subtle animated ripples, drifting bubbles and a slow light sweep, a glossy white acrylic top bar with a lane-rope trim, and floating acrylic scoreboards with a blurred glass backing.

**Game:** Physics Ricochet Aim ("Current Bank Shot") — Ash's hydro-volt shot sits on a launch pad at the bottom of the pool. Pull back and release to sling the shot like a slingshot. The shot bounces off the pool walls and 5 floating bumper buoys, and is bent by 3 whirlpool traps that guard Misty's Starmie in the centre pool. Land 3 bank shots on Starmie in 8 turns.

**Escape trigger:** land 3 bank shots before the 8 turns run out. Gold rings spin around Starmie, the Cascade Badge is claimed, and the win card links to `page6.html`.

Game numbers (top of the script in `page5.html`):

| Rule | Value |
| --- | --- |
| Turns | 8 shots per round (`TURNS = 8`). Each launch uses 1 turn. |
| Bank shots needed | 3 (`NEED = 3`). |
| Bank shot | The shot hits Starmie after at least 1 bounce off a pool wall or a bumper buoy. |
| Direct hit | A hit on Starmie with 0 bounces does not count and still uses the turn. |
| Aim | Press anywhere on the pool and drag. The shot flies in the opposite direction of the drag (pull back to aim). The drag length sets the power. A pull under 14% of full power cancels and uses no turn. |
| Launch speed | 0.50 × the smaller pool side per second at the lowest power, up to 1.22 × at full power. |
| Pool walls | The shot reflects off the 4 pool walls and keeps 94% of its speed. |
| Bumper buoys | 5 round buoys at fixed spots. The shot reflects off a buoy and keeps 94% of its speed. Each bounce counts for the bank rule. |
| Whirlpool traps | 3 traps: left, centre and right below Starmie. Inside a trap's pull circle (radius 10% of the smaller pool side, kept between 22 px and 66 px) the shot is pulled toward the centre. If it reaches the dark core (34% of that radius) the shot is lost. |
| Starmie | Guards the centre of the pool. A hit lands when the shot centre is inside Starmie's hit radius (6.2% of the smaller pool side, kept between 20 px and 44 px) plus 85% of the shot radius. |
| Water drag | The shot slows in the water. A shot ends when it slows below 7.5% of the smaller pool side per second, or after 8 s. |
| Reset | **↻ Reset Round** clears the bank shots, turns and effects and puts the shot back on the pad. **Try Again** on the lose card does the same. |

Page 5 flow:

1. **Intro at the pool:** full-screen aqua pool with five lane ropes, drifting ripples and a light sweep. The acrylic sign reads "CERULEAN GYM POOL · CURRENT BANK SHOT". Ash and Pikachu face Misty and her Starmie across the pool. An acrylic card plays 6 lines between Ash, Misty and Pikachu (Starmie guards the centre pool behind whirlpool traps, so the shot must be banked). The last button is **Take the Shot ▶**.
2. **Current Bank Shot (Game):** the pool appears as a top-down rink inside a white foam border, with 5 lane ropes, 5 bumper buoys, 3 whirlpool traps and Starmie in the centre. Floating acrylic scoreboards show **BANK SHOTS** (3 drop lamps and count), **TURNS LEFT** and **↻ Reset Round**. Press and drag on the pool to pull the hydro-volt shot back from the pad: a dotted aim line shows the first contact, a ring shows the power, and the hint pill hides while you aim. Release to shoot. Wall and buoy bounces make a hit a bank shot. A whirlpool core swallows the shot. A direct hit does not count. When turns reach 0 before 3 bank shots, the **OUT OF TURNS!** card shows with **Try Again**.
3. **Win:** when the 3rd bank shot lands, Starmie spins inside gold rings, the **+1 BANK SHOT!** and **CASCADE BADGE!** banners float up, and after 1.5 s the **CASCADE BADGE CLAIMED!** card shows the Cascade Badge art, bank shots 3 / 3 and turns left. **Next Page ▶** links to `page6.html`.

### Page 6 — Vermilion Harbor: Save the Cargo (`page6.html`)

No bugs yet.

**Theme:** Vintage Nautical Ship Logbook — stormy navy sea and sky, weathered teakwood deck planks, riveted brass portholes, and a gently tilting horizon that simulates rough waves.

**Game:** Dynamic Drag-and-Drop Sorting ("Save the Cargo") — Team Rocket's heist collides with an ocean storm. Crates slide across the rocking deck. Drag each genuine Poké Ball crate into the steel safe and toss each rigged decoy Voltorb crate overboard.

**Escape trigger:** recover 12 real Poké Balls before the deck-flood timer empties. Each wrong drop costs 5 seconds.

Game numbers (top of the script in `page6.html`):

| Rule | Value |
| --- | --- |
| Timer | 45 s (`START_MS = 45000`). The deck-flood bar drains to 0%. |
| Real Poké Balls needed | 12 (`NEED = 12`) |
| Wrong drop | −5 s (`PENALTY_MS = 5000`): a decoy dropped in the safe, or a real ball dropped overboard. A decoy overboard is free. |
| New crates | one every 0.9 s (`SPAWN_MS = 900`), up to 6 crates on deck (`MAX_CRATES = 6`) |
| Crate mix | a shuffled bag of blocks with 3 real balls and 2 decoys. The first crate of a round is always real. |
| Lanes | 3 lanes at 30%, 55% and 80% of the deck height (`LANE_Y`). A new crate goes to the lane with the fewest crates. |
| Drag | pointer events (mouse or touch). The drop is tested against the STEEL SAFE zone and the OVERBOARD sea zone. |
| Reset | **↻ Reset Round** restarts the round. **Try Again** on the lose card does the same. |

Page 6 flow:

1. **Intro on the deck:** stormy harbor with the tilting deck, crates, Ash, Pikachu and two Team Rocket grunts. A logbook card plays 6 dialogue lines (Team Rocket's heist, the storm, real balls vs Voltorb decoys). The last button is **Board the Deck ▶**.
2. **Save the Cargo (Game):** crates slide across the rocking deck. HUD cards show **REAL POKÉ BALLS** (x / 12), **DECK FLOOD TIMER** and **MISSORTS**. Drag a crate to the steel safe or over the rail into the sea. A real ball in the safe adds 1. A wrong drop flashes and costs 5 seconds.
3. **Lose:** when the timer reaches 0, the **THE DECK IS FLOODED!** card appears with **Try Again**.
4. **Win:** when the 12th real ball lands in the safe, the **CARGO SECURED!** card appears. **Next Page ▶** links to `page7.html`.

### Page 7 — Vermilion Gym: Agility Overdrive (`page7.html`)

No bugs yet.

**Theme:** High-Voltage Arcade Cabinet — pitch black, acid warning yellow, sharp hazard stripes and oscillating waveform borders.

**Game:** Multi-Lane Rhythm Dodge ("Agility Overdrive") — Ash refuses the Thunder Stone and relies on pure speed against Lt. Surge's Raichu. Bolt barrages drop down 4 vertical lanes mapped to the arrow keys (↑ ↓ ← →). Tap each key as the bolt hits the strike bar to dodge and build combo speed.

**Escape trigger:** chain 15 clean dodges with at most 2 misses to outpace Raichu and earn the Thunder Badge.

Game numbers (top of the script in `page7.html`):

| Rule | Value |
| --- | --- |
| Clean dodges needed | 15 (`NEED = 15`) |
| Misses allowed | 2 (`MAX_MISS = 2`). The 3rd miss loses the round. |
| Lanes | 4 lanes: lane 0 = ↑, lane 1 = ↓, lane 2 = ←, lane 3 = → (`LANE_KEYS`) |
| Bolt travel | 1.5 s from the top to the strike bar (`TRAVEL_MS = 1500`) |
| Hit window | ±170 ms around the strike bar (`HIT_WINDOW = 170`) |
| Strike bar | at 80% of the lane area height (`STRIKE_PCT = 0.80`) |
| Miss | pressing a lane key when no bolt is in the hit window in that lane, or letting a bolt pass the strike bar |
| Speed | a new bolt every `max(340, 620 − hits × 17)` ms, so the barrage gets faster with each clean dodge |
| Countdown | 4 words, 560 ms each, before the first bolt |
| Input | keyboard `keydown` and the 4 on-screen arrow pads (`pointerdown`) |
| Reset | **↻ Reset Round** restarts the round. **Try Again** on the lose card does the same. |

Page 7 flow:

1. **Intro at the gym:** arcade cabinet screen with the "VERMILION GYM · AGILITY OVERDRIVE" sign, Ash, Pikachu, Lt. Surge and Raichu. A card plays 6 lines (Ash refuses the Thunder Stone and chooses speed). The last button is **Start Overdrive ▶**.
2. **Agility Overdrive (Game):** 4 vertical lanes with a strike bar near the bottom. HUD cards show **CLEAN DODGES** (x / 15), **MISSES LEFT** and **COMBO**. Tap ↑ ↓ ← → (or the arrow pads) as each bolt crosses the strike bar. A clean dodge flashes the lane and raises the combo. A miss flashes the lane red and uses one of the 2 allowed misses.
3. **Lose:** on the 3rd miss, the **OVERLOADED!** card appears with **Try Again**.
4. **Win:** on the 15th clean dodge, the **THUNDER BADGE EARNED!** card appears. **Next Page ▶** links to `page8.html`.

### Page 8 — Lavender Town: Tune the Silph Scope (`page8.html`)

No bugs yet.

**Theme:** Spectral Static & Haunted Fog — desaturated lavender, CRT scanlines, drifting mist and flickering monochrome sepia cards.

**Game:** Analog Frequency Calibration ("Tune the Silph Scope") — the Pokémon Tower screen shows unreadable static ghosts. Drag two analog dials (Wavelength and Phase Gain) to align the draggable lens mask over the spirit until the static sharpens into Marowak's hidden warning message.

**Escape trigger:** dial in the exact frequency range to read Mr. Fuji's passcode and enter it into the tower seal.

Game numbers (top of the script in `page8.html`):

| Rule | Value |
| --- | --- |
| Wavelength target | 65 ± 6 (`WL_TARGET = 65`, `TOL = 6`). Starts at 12. |
| Phase Gain target | 35 ± 6 (`GAIN_TARGET = 35`, `TOL = 6`). Starts at 86. |
| Dials | drag the knob, or use the − / + buttons (arrow keys also work on the knob). |
| Signal | 100% when both dials are inside their ±6 range. |
| Lens | drag the round lens mask on the scope. Radius `clamp(min(w, h) × 0.2, 46, 96)` px. |
| Reveal | the signal must be tuned and the lens must stay within `lensR × 0.55` of the spirit's centre for 0.6 s (`REVEAL_TIME`). |
| Seal code | `529` (`CODE`) |
| Keypad | 1–9, CLR, 0, OPEN. A wrong code shakes the seal. |
| Reset | **↻ Reset Scope** puts the dials, lens and keypad back to the start. |

Page 8 flow:

1. **Intro at the tower:** lavender fog, CRT scanlines and the "POKÉMON TOWER · TUNE THE SILPH SCOPE" sign with Ash, Pikachu and Marowak. A sepia card plays 6 lines (Marowak's warning, Mr. Fuji's passcode, the tower seal). The last button is **Open the Silph Scope ▶**.
2. **Tune the Silph Scope (Game):** the scope screen shows static and a faint ghost. The panel holds the WAVELENGTH and PHASE GAIN dials, the SIGNAL meter and the tower seal keypad. Tune both dials until SIGNAL is 100%, then drag the lens onto the spirit and hold it there for 0.6 s. The static clears and the warning message shows Mr. Fuji's passcode. Enter the 3-digit code on the keypad and press OPEN.
3. **Win:** with the right code, the **THE SPIRIT RESTS!** card appears. **Next Page ▶** links to `page9.html`.

### Page 9 — Celadon City: Behind the Poster (`page9.html`)

No bugs yet.

**Theme:** Split Greenhouse to Retro Casino — a lush emerald botanical glasshouse that shifts abruptly into glowing neon magenta and gold arcade slots.

**Game:** Web-Escape DOM Detective ("Behind the Poster") — after extinguishing 3 rapid-click fire hotspots in Erika's greenhouse, you land in the Game Corner where no exit button exists. Peel the loose corner of the poster, or inspect the page (Elements / DevTools) to find the HTML comment with the code, and use the hidden Team Rocket switch.

**Escape trigger:** reveal and click the hidden basement lever button, or submit the comment-embedded code `8621`.

Game numbers (top of the script in `page9.html`):

| Rule | Value |
| --- | --- |
| Fires | 3 hotspots, each with a heat bar that starts at 100% |
| Click | −20% heat per click (`FIRE_HIT = 20`) |
| Heat regen | +5% every 480 ms (`FIRE_REGEN = 5`, `REGEN_MS = 480`), but only after 650 ms with no click on that fire (`REGEN_DELAY = 650`) |
| Fire out | heat reaches 0%. All 3 out → 620 ms flash → the casino appears. |
| Poster peel | drag the poster's loose corner at least 80% of 110 px (`PEEL_DONE = 0.8`, `PEEL_DIST = 110`). The poster peels away and shows the **PULL BASEMENT LEVER** button. |
| Code route | the casino HTML comment holds the code `8621` (`CODE`). Type it in the code box and press Submit. A wrong code shakes the box. |
| Reset | **↻ Reset Room** returns to the greenhouse with the 3 fires burning again. |

Page 9 flow:

1. **Intro at the gym:** emerald glasshouse with the "CELADON GYM · BEHIND THE POSTER" sign, Ash, Pikachu, Erika and a Voltorb. A card plays 6 lines (Team Rocket's fires, the secret switch under the Game Corner). The last button is **Step into the Greenhouse ▶**.
2. **Greenhouse fires:** click each fire fast until its heat bar hits 0%. The heat grows back if you stop clicking. HUD shows **GREENHOUSE FIRES** left.
3. **Game Corner:** the room switches to neon magenta and gold slots. There is no exit button. Two routes:
   - **Peel the poster:** drag the loose poster corner. The poster peels away and shows the hidden **PULL BASEMENT LEVER** button. Click it.
   - **Inspect the page:** open DevTools (Elements) and read the HTML comment in the casino section. It holds the code `8621`. Type it in the code box and press Submit.
4. **Win:** either route opens the basement lift. The **GAME CORNER CLEARED!** card shows fires out 3 / 3. **Next Page ▶** links to `page10.html`.

Note: the HTML comment with `8621` is a deliberate in-game clue for the player, not a bug clue.

### Page 10 — Saffron City: Hack the Warp Matrix (`page10.html`)

No bugs yet.

**Theme:** Corporate Security Lockdown — stark white, brushed steel grey, flashing crimson alert badges and monospaced elevator schematics.

**Game:** Deductive Teleporter Routing ("Hack the Warp Matrix") — Team Rocket scrambled Silph Co.'s floor-warp pads. Read the 4 employee clue logs and trace the exact sequence of pad clicks to move Ash from the Lobby (Floor 1) to Giovanni's Floor 11 office.

**Escape trigger:** step onto the correct warp-pad sequence without hitting the lockdown trap limit.

Game numbers (top of the script in `page10.html`):

| Rule | Value |
| --- | --- |
| Floors | 1 to 11 (`TOP_FLOOR = 11`). Start on Floor 1. |
| Blue pad | +2 floors |
| Red pad | +3 floors |
| Yellow pad | −1 floor |
| Floor 5 loop | blue and yellow pads reset to Floor 1. Only the red pad breaks the loop and lifts to Floor 8. |
| Trap | a pad that lands above Floor 11 or below Floor 1. Each trap costs 1 security life. |
| Lives | 3 (`START_LIVES = 3`). The 3rd trap trips the full lockdown. |
| Win | land on Floor 11. |
| Shortcuts | keyboard `b` / `r` / `y` or `1` / `2` / `3` |
| Reset | **↻ Reset Route** returns to Floor 1. **Try Again** on the lose card does the same. |

Page 10 flow:

1. **Intro in the lobby:** steel-white lobby with the "SILPH CO. · HACK THE WARP MATRIX" sign, Ash, Pikachu, Giovanni and two Rocket grunts. A card plays 6 lines (the lockdown, the pad rules, Floor 5). The last button is **Enter the Silph Lobby ▶**.
2. **Hack the Warp Matrix (Game):** HUD shows **FLOOR**, **SECURITY LIVES** and **WARP MOVES**. The schematic lists the floors and the 4 intercepted employee logs. Click the blue, red or yellow pad to warp. A trap flashes the alarm and costs a life. One clean route is red → red → blue → blue (1 → 4 → 7 → 9 → 11). Another is blue → blue → red → red (1 → 3 → 5 → 8 → 11).
3. **Lose:** on the 3rd trap, the **LOCKDOWN!** card appears with **Try Again**.
4. **Win:** landing on Floor 11 opens the **WARP MATRIX HACKED!** card. **Next Page ▶** links to `page11.html`.

### Page 11 — Saffron Gym: Break Sabrina's Focus (`page11.html`)

No bugs yet.

**Theme:** Surreal Op-Art Illusion — high-contrast checkerboards, tilted perspective cards and stark magenta-and-black colour inversions.

**Game:** Anti-UX Reverse Psychology ("Break Sabrina's Focus") — Sabrina bends the page itself: buttons dodge the cursor, fake "Back to Lobby" popups try to scare you off, colour-word traps trick your eyes, and Haunter hides behind deceptive prompts. Read literally and outsmart 5 escalating UI mind-benders.

**Escape trigger:** clear all 5 traps without clicking a decoy to trigger Haunter's laugh and win the Marsh Badge.

Game numbers (top of the script in `page11.html`):

| Trap | Prompt | Decoy | Correct click |
| --- | --- | --- | --- |
| 1 | A button that runs from the cursor | **RUN AWAY** | **HOLD STILL** |
| 2 | A fake popup | **BACK TO LOBBY** | the popup's **×** close button |
| 3 | Colour words in wrong inks | the word "YELLOW" in magenta ink, the word "BLUE" in white ink, and the button "YELLOW" | the word **RED** written in yellow ink |
| 4 | Haunter hides behind one of two prompts | the prompt Haunter sits over | the other prompt |
| 5 | Three quit buttons | **QUIT**, **GIVE UP**, **BACK TO LOBBY** | **STAY** |

| Rule | Value |
| --- | --- |
| Decoy click | resets to Trap 1 after 680 ms and adds 1 to **DECOYS CLICKED** |
| Colour inversion | the whole mind room inverts colours on each trap (`.mind.inv`) |
| Win | clear all 5 traps. |
| Reset | **↻ Reset Room** returns to Trap 1. |

Page 11 flow:

1. **Intro in the mind room:** op-art checkerboard with the "SAFFRON GYM · BREAK SABRINA'S FOCUS" sign, Ash, Pikachu, Sabrina and Haunter. A card plays 6 lines (read every prompt literally, a decoy sends you back to Trick 1). The last button is **Enter the Mind Room ▶**.
2. **Break Sabrina's Focus (Game):** HUD shows **MIND-BENDERS** (x / 5) and **DECOYS CLICKED**. Each trap shows one tilted card. Click only what the prompt asks for. A decoy click flashes the card, counts the decoy and sends you back to Trap 1.
3. **Win:** after Trap 5, Haunter laughs and the **MARSH BADGE WON!** card appears. **Next Page ▶** links to `page12.html`.

### Page 12 — Cinnabar Island: Meltdown Path (`page12.html`)

No bugs yet.

**Theme:** Volcanic Basalt & Magma — cracked obsidian stone tiles, rising ember specks, glowing orange heat bars and thermal shimmer frames.

**Game:** Single-Pass Collapsing Grid ("Meltdown Path") — inside Blaine's volcano arena, stepping off a rock tile cracks it into lava permanently. Guide Ash across the 6×6 grid step by step to collect 4 coolant orbs and hit Magmar's switch, touching each tile at most once without trapping yourself.

**Escape trigger:** reach the opposite blast door with all 4 coolant orbs intact and the switch pressed to win the Volcano Badge.

Game numbers (top of the script in `page12.html`):

| Rule | Value |
| --- | --- |
| Grid | 6 × 6 (`SIZE = 6`) with 10 wall cells (`WALLS`) and 26 rock tiles |
| Start | bottom-left tile (row 5, column 0) |
| Coolant orbs | 4 (`ORB_CELLS`): (2,2), (0,4), (5,4), (4,2) |
| Magmar switch | (3,2) |
| Blast door | (3,1). It stays locked until all 4 orbs are collected and the switch is pressed. |
| Move | click a rock tile that touches Ash's tile (up, down, left or right). A click on a non-touching tile is rejected. |
| Collapse | the tile Ash steps off turns to lava and can never be used again. |
| Trap | when no touching rock tile is left and the door is not open, the round is lost. |
| Solution | 21 moves (`SOLUTION`), 22 tiles touched |
| Reset | **↻ Reset Path** restarts the grid. **Try Again** on the lose card does the same. |

Page 12 flow:

1. **Intro at the arena:** volcanic basalt arena with the "CINNABAR ISLAND · MELTDOWN PATH" sign, Ash, Pikachu, Blaine and Magmar. A card plays 6 lines (the collapsing tiles, the 4 orbs, the switch, the blast door). The last button is **Step onto the Arena ▶**.
2. **Meltdown Path (Game):** HUD shows **COOLANT ORBS** (x / 4), **MAGMAR SWITCH** (ON / OFF) and **STEPS**. Click a touching rock tile to move. The tile behind Ash cracks into lava. Collect all 4 orbs, step on the switch, then reach the blast door.
3. **Lose:** if Ash has no legal move left, the **TRAPPED IN LAVA!** card appears with **Try Again**.
4. **Win:** reaching the open blast door shows the **VOLCANO BADGE WON!** card with 22 tiles and 21 steps. **Next Page ▶** links to `page13.html`.

### Page 13 — Viridian Gym: Expose Giovanni (`page13.html`)

No bugs yet.

**Theme:** Classified Noir Dossier — aged manila folder sheets, redacted black tape strips, crimson wax stamps and a detective-string corkboard.

**Game:** Cipher & Evidence-Board Linking ("Expose Giovanni") — four intercepted Team Rocket memos are encrypted with an earth-rune substitution cipher. Decode the shifted text clues, then drag red strings on the corkboard to pair the right Agent → Hideout → Badge Stamp → Vault Digit.

**Escape trigger:** lock in the correct 4-digit Syndicate Shutdown PIN to disband Team Rocket and seize the Earth Badge.

Game numbers (top of the script in `page13.html`):

| Rule | Value |
| --- | --- |
| Cipher | each letter is shifted forward by 3. Decode by shifting back 3 (A → X, B → Y, C → Z ...). The rune key strip on the page shows the pairs. |
| Memo 01 | `EXWFK · PW PRRQ · ERXOGHU · IRXU` → BUTCH · MT MOON · BOULDER · 4 |
| Memo 02 | `FDVV LGB · FHODGRQ JDPH FRUQHU · UDLQERZ · VHYHQ` → CASSIDY · CELADON GAME CORNER · RAINBOW · 7 |
| Memo 03 | `SURWRQ · VLOSK FR · PDUVK · WZR` → PROTON · SILPH CO. · MARSH · 2 |
| Memo 04 | `SHWUHO · ODYHQGHU WRZHU · YROFDQR · QLQH` → PETREL · LAVENDER TOWER · VOLCANO · 9 |
| Corkboard | 4 columns of 4 cards: Agents, Hideouts, Badge Stamps, Vault Digits. The cards are shuffled each round. |
| Tie a string | drag a card onto a card in the next column. A red string is drawn between them. A new string from the same card replaces its old one. |
| Clear | click a card to remove its strings. |
| PIN preview | shows the 4 digits derived from the board: `·` = chain incomplete, `?` = wrong chain, a digit = a complete true chain. |
| PIN | `4729` (`PIN`) |
| Reset | **↻ Reset Board** reshuffles the cards and clears the strings and the PIN box. |

Page 13 flow:

1. **Intro at the gym:** noir dossier desk with the "CASE FILE 013 · EXPOSE GIOVANNI" sign, Ash, Pikachu and Giovanni. A card plays 6 lines (the 4 memos, the cipher, the corkboard, the shutdown PIN). The last button is **Open the Case File ▶**.
2. **Expose Giovanni (Game):** the 4 memos and the rune key strip sit on the left; the corkboard sits on the right. Decode each memo, then drag strings: Agent → Hideout → Badge Stamp → Vault Digit. The PIN preview shows the digits as the chains complete. Type the 4-digit PIN and press **LOCK IN PIN**.
3. **Win:** with the right PIN and all 12 true links, the **TEAM ROCKET DISBANDED!** card shows 12 / 12 links. **Next Page ▶** links to `page14.html`.

### Page 14 — Indigo Plateau: Beat Blue (`page14.html`)

No bugs yet.

**Theme:** Championship Broadcast Jumbotron — royal gold, deep velvet crimson, floodlight flares and live TV-scoreboard framing.

**Game:** Tactical 6-vs-6 Counter Battle ("Beat Blue") — Blue's active Pokémon and energy telegraph hint at his next move. Swap smartly between Ash's 6 team cards, manage finite move PP and 3 team shields, and exploit elemental type matchups to protect your HP until Blue's full roster drops.

**Escape trigger:** knock out Blue's sixth Pokémon before Ash's team faints to fire the stadium confetti and unlock Cerulean Cave.

Game numbers (top of the script in `page14.html`):

| Rule | Value |
| --- | --- |
| Ash's team | Pikachu (Thunderbolt, Electric, 40, PP 5, HP 100), Charizard (Flamethrower, Fire, 45, PP 4, HP 110), Bulbasaur (Vine Whip, Grass, 40, PP 5, HP 105), Squirtle (Bubble Beam, Water, 40, PP 5, HP 100), Snorlax (Body Slam, Normal, 38, PP 6, HP 130), Pidgeot (Wing Attack, Flying, 40, PP 5, HP 100) |
| Blue's team | Pidgeot (HP 80: Quick Attack 26, Wing Attack 30), Alakazam (HP 75: Psybeam 34, Tri Attack 28), Rhydon (HP 100: Rock Slide 32, Earthquake 34), Exeggutor (HP 90: Razor Leaf 32, Psychic 34), Arcanine (HP 95: Flamethrower 34, Take Down 30), Blastoise (HP 150: Hydro Pump 36, Skull Bash 32) |
| Type chart | super effective ×2, not very effective ×0.5, immune ×0 (for example Electric does nothing to Ground, Ground does nothing to Flying) |
| Telegraph | Blue's next move is shown before every turn. Blue alternates between its two moves. |
| Attack | uses 1 PP of the active Pokémon's move and deals `power × type multiplier`. If Blue's Pokémon faints, Blue sends the next one and does not attack that turn. |
| Swap | click a team card to swap. Blue then attacks the new Pokémon with the telegraphed move. |
| Shield | 3 team shields. A shield blocks the telegraphed move with no damage. |
| Faint | a fainted Pokémon cannot be chosen. After a faint, choosing the next Pokémon is free (Blue does not attack again). |
| Win | all 6 of Blue's Pokémon faint. |
| Lose | all 6 of Ash's Pokémon faint. |
| Reset | **↻ Reset Battle** restarts the battle. **Try Again** on the lose card does the same. |

Page 14 flow:

1. **Intro at the stadium:** crimson-and-gold stadium with floodlight flares and the "INDIGO PLATEAU · BEAT BLUE" jumbotron sign, Ash, Pikachu, Blue and Blastoise. A press card plays 6 lines (the final, the telegraph, type matchups, PP and shields). The last button is **Start the Battle ▶**.
2. **Beat Blue (Game):** the live scoreboard shows Ash's 6 team pips, Blue's 6 pips, the turn number and the 3 shields. Blue's panel shows its active Pokémon, HP and **NEXT MOVE** telegraph. Ash's panel shows the active Pokémon, HP and move. The team strip holds Ash's 6 cards (HP bar and PP). Buttons: **ATTACK — <move> (PP n)** and **SHIELD (n)**. The feedback pill reports each turn.
3. **Lose:** when Ash's last Pokémon faints, the **YOUR TEAM FAINTED!** card shows Blue Pokémon KO'd and turns, with **Try Again**.
4. **Win:** when Blue's last Pokémon faints, gold confetti falls, and the **ASH IS THE CHAMPION!** card shows turns, shields left and team alive. **Next Page ▶** links to `page15.html`.

### Page 15 — Cerulean Cave: Stabilize Mewtwo (`page15.html`)

No bugs yet.

**Theme:** Minimalist Bio-Lab Terminal — void black, stark clinical wireframe lines, neon violet DNA double-helix SVGs and a silent blinking terminal cursor.

**Game:** Rhythmic Pulse Echo ("Stabilize Mewtwo") — Mewtwo's chamber runs on an unstable psychic containment console that emits escalating sequences of silent light pulses and optional Web Audio tones. Mirror the exact pulse pattern back across 3 faster waves to harmonize the twin DNA sine frequencies and end the standoff peacefully.

**Escape trigger:** complete all 3 synchronization phases to unlock the Victory screen, the final escape code and the completion timestamp.

Game numbers (top of the script in `page15.html`):

| Rule | Value |
| --- | --- |
| Waves | 3. Wave 1: 4 pulses, 640 ms apart. Wave 2: 5 pulses, 540 ms apart. Wave 3: 6 pulses, 440 ms apart. |
| Nodes | 4 nodes: circle, triangle, square, diamond. Each wave makes a new random sequence with no two same nodes in a row. |
| Watch | the nodes light in order, one by one. Clicks during the watch phase are ignored. |
| Repeat | click the nodes in the same order. Each correct click fills one progress dot. |
| Wrong click | the console shakes, the node flashes red and the same wave restarts with a new sequence. The mistake is counted. |
| Stability | 0% → 33% → 66% → 100%. Each stabilized wave pulls the two DNA strands closer together. |
| Tone | optional Web Audio sine tones (E4, G4, C5, E5), off by default. **♪ TONE: OFF / ON** toggles them. |
| Win | after Wave 3, the helix turns mint green and the win card shows the final escape code `MEW-151-CAVE`, waves synced, out-of-sync clicks, time and the completion timestamp. |
| Reset | **↻ RESTART SYNC** restarts from Wave 1. **Play Again** on the win card does the same. |

Page 15 flow:

1. **Intro in the lab:** void-black lab with a neon violet DNA helix, Mewtwo in a containment ring and the "CERULEAN CAVE · CONTAINMENT TERMINAL 01" terminal. The terminal plays 6 lines (Mewtwo's chamber is unstable, mirror the pulse across 3 waves). The last button is **Begin Synchronization ▶**.
2. **Stabilize Mewtwo (Game):** the left column shows the DNA helix, Mewtwo and the **STABILITY** readout. The console shows **WAVE n / 3**, the pulse count and speed, the status line, the progress dots and the 4 nodes. Watch the pulses, then repeat them. A wrong click restarts the wave.
3. **Win:** after Wave 3, the helix turns mint green and the **MEWTWO IS STABILIZED** card shows the final escape code `MEW-151-CAVE`, waves synced 3 / 3, out-of-sync clicks, time and the completion timestamp. **Back to Page 1** links to `index.html`. There is no next page.

## Notes

- The pages have no bug hints, bug buttons, step labels, or fix-it buttons. Page 1 uses DevTools as the only bug-fixing tool. Pages 2–15 have no bugs yet.
- The page source has no bug clues: no stored bug strings, no `bugCode`, no game command API, and no comments that name bugs. On Page 1 the bugs live in the real page CSS/HTML. Page 9 has one HTML comment in the casino section that holds the code `8621`; it is a deliberate in-game clue for the player, not a bug clue. Page 13's cipher (shift +3) and PIN (`4729`) are game content, not bug clues.
- Page 1 does not test its bugs at load, so the console stays clean until the player edits the page. It reacts to edits with MutationObservers on its live CSS/HTML (`#curtainCss`, `#arena`). A good edit prints **✔** and moves the game on. A bad edit prints **✖**.
- Pages 2–15 print only a load banner on the console. They have no bug checks and no `window.game`.
- Thunder never flashes or shakes the whole page. On Page 1 the lab zap is a glow and sparks around Ash. In the dodge arena, the bolt lands on the strike circle, and a hit only flashes Ash. Page 2 has no thunder: Beedrill stingers, block bursts and hit flashes stay inside the clearing. Page 3 has no thunder either: the only effects are water flow, leak markers, sprinkler spray and the soaked Onix. Page 4 has no thunder: the only effects are the flashlight circle, decoy bumps, socket fills and the cyan altar flash, which fills only the cavern panel, not the top bar. Page 5 has no thunder either: the only effects are water ripples, bounces, whirlpool swirls, bubbles, hit rings and sparks, all inside the pool canvas. Page 6 has no thunder: the only effects are the rocking deck, crate slides, drop flashes and the flood timer. Page 7 has no thunder flashes: bolts fall inside the lane area only, and a miss flashes the lane. Page 8 has no thunder: the only effects are static, fog, the lens and the scope screen. Page 9 has no thunder: the only effects are fire heat bars, the greenhouse-to-casino flash inside the game panel, and the poster peel. Page 10 has no thunder: the only effects are the warp flash, alarm badges and the schematic. Page 11 has no thunder: the only effects are colour inversions, card flips and shakes inside the mind room. Page 12 has no thunder: the only effects are lava tiles, ember specks and the blast door. Page 13 has no thunder: the only effects are red strings, stamps and the PIN panel. Page 14 has no thunder: the only effects are floodlight flares, confetti and hit flashes inside the stadium. Page 15 has no thunder: the only effects are node pulses, the helix and the terminal cursor.
- All fifteen pages are full screen: body is a flex column, the top bar is fixed height, and the scene fills the rest of the viewport with no boxed frame and no scroll.
- Each page has its own look and game. Page 1 is a bedroom → lab → keyboard dodge game in a night-sky arena. Page 2 is a full-bleed daylight forest with a cursor-shield survival game. Page 3 is a slate-and-brass blueprint quarry with a pipe-rotation circuit puzzle. Page 4 is an obsidian cave with glowing cyan crystals and a flashlight hidden-object drag game. Page 5 is a bright aqua pool with lane ropes and floating acrylic scoreboards, with a slingshot physics ricochet game drawn on a canvas. Page 6 is a stormy nautical ship deck with a drag-and-drop crate sorting game. Page 7 is a black-and-yellow arcade cabinet with a 4-lane arrow-key rhythm dodge game. Page 8 is a lavender CRT fog room with an analog dial and lens calibration game. Page 9 is a split emerald greenhouse → neon magenta casino with a fire-click phase and a DOM detective phase. Page 10 is a steel-white corporate lockdown screen with a warp-pad routing puzzle. Page 11 is a magenta-and-black op-art room with 5 reverse-psychology UI traps. Page 12 is a volcanic basalt arena with a 6×6 collapsing-tile path puzzle. Page 13 is a noir folder-and-corkboard case file with a shift cipher and red-string linking board. Page 14 is a crimson-and-gold stadium jumbotron with a 6-vs-6 type-matchup battle. Page 15 is a void-black bio-lab terminal with a 3-wave pulse echo game and a DNA helix.

## Assets

All images and fonts are saved in `assets/` so the game runs offline.

| File | Used for | Source |
| --- | --- | --- |
| `ash.png` | Ash (Page 1 bedroom, lab, arena; Page 2 intro and win card; Pages 3–14 intros) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/ash.png` |
| `prof-oak.png` | Professor Oak (Page 1 lab) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/oak.png` |
| `pikachu.gif` | Pikachu (Page 1 lab, arena, win card; Page 2 intro, HUD trust icon, stump, win card; Pages 3–14 intros; Page 14 team card and battle panel) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/25.gif` |
| `beedrill.gif` | Beedrill (Page 2 canopy, diving stingers, lose card) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/15.gif` |
| `brock.png` | Brock (Page 3 intro, boss card) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/brock.png` |
| `onix.gif` | Onix (Page 3 intro, boss card) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/95.gif` |
| `clefairy.gif` | Clefairy (Page 4 intro, ritual ring, win card art) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/35.gif` |
| `zubat.gif` | Zubat (Page 4 intro, sleeping decoys in the cavern) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/41.gif` |
| `misty.png` | Misty (Page 5 intro) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/misty.png` |
| `starmie.gif` | Starmie (Page 5 intro, centre guard in the pool) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/121.gif` |
| `rocketgrunt.png` | Team Rocket grunt (Page 6 intro, Page 10 intro) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/rocketgrunt.png` |
| `rocketgruntf.png` | Team Rocket grunt (Page 6 intro, Page 10 intro) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/rocketgruntf.png` |
| `ltsurge.png` | Lt. Surge (Page 7 intro) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/ltsurge.png` |
| `raichu.gif` | Raichu (Page 7 intro) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/26.gif` |
| `marowak.gif` | Marowak (Page 8 intro and scope spirit) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/105.gif` |
| `erika.png` | Erika (Page 9 intro) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/erika.png` |
| `voltorb.gif` | Voltorb decoy crates (Page 6 game), Voltorb (Page 9 intro) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/100.gif` |
| `giovanni.png` | Giovanni (Page 10 intro, Page 13 intro) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/giovanni.png` |
| `sabrina.png` | Sabrina (Page 11 intro) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/sabrina.png` |
| `haunter.gif` | Haunter (Page 11 intro and Trap 4) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/93.gif` |
| `blaine.png` | Blaine (Page 12 intro) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/blaine.png` |
| `magmar.gif` | Magmar (Page 12 intro and switch) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/126.gif` |
| `blue.png` | Blue (Page 14 intro) | Pokémon Showdown trainer sprites — `https://play.pokemonshowdown.com/sprites/trainers/blue.png` |
| `charizard.gif` | Charizard (Page 14 team card and battle panel) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/6.gif` |
| `bulbasaur.gif` | Bulbasaur (Page 14 team card and battle panel) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/1.gif` |
| `squirtle.gif` | Squirtle (Page 14 team card and battle panel) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/7.gif` |
| `snorlax.gif` | Snorlax (Page 14 team card and battle panel) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/143.gif` |
| `pidgeot.gif` | Pidgeot (Page 14 team card and Blue's first Pokémon) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/18.gif` |
| `alakazam.gif` | Alakazam (Page 14 Blue's team) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/65.gif` |
| `rhydon.gif` | Rhydon (Page 14 Blue's team) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/112.gif` |
| `exeggutor.gif` | Exeggutor (Page 14 Blue's team) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/103.gif` |
| `arcanine.gif` | Arcanine (Page 14 Blue's team) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/59.gif` |
| `blastoise.gif` | Blastoise (Page 14 intro and Blue's last Pokémon) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/9.gif` |
| `mewtwo.gif` | Mewtwo (Page 15 intro and helix column) | PokéAPI sprites — `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/versions/generation-v/black-white/animated/150.gif` |
| `fonts/nunito-latin.woff2` | Body text (Nunito, variable weight) | Google Fonts — `https://fonts.gstatic.com/s/nunito/v32/XRXV3I6Li01BKofINeaB.woff2` |
| `fonts/lilita-one-latin.woff2` | Names, headings, buttons | Google Fonts — `https://fonts.gstatic.com/s/lilitaone/v17/i7dPIFZ9Zz-WBtRtedDbYEF8RQ.woff2` |
| `fonts/press-start-2p-latin.woff2` | Pixel labels and countdown | Google Fonts — `https://fonts.gstatic.com/s/pressstart2p/v16/e3t4euO8T-267oIAQAu6jDQyK3nVivM.woff2` |

Pokémon sprite rights belong to Nintendo, Game Freak and The Pokémon Company. Fonts are under the SIL Open Font License. This is a fan project for learning.
