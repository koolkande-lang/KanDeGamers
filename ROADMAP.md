# KanDe Bros — Roadmap

**Three games now.** Nothing is uploaded yet.

## 📁 The site is now five files

| File | What it is |
|---|---|
| `index.html` | **KanDe Bros hub** — the front page listing all three games |
| `about.html` | **All About KanDe Bros** — the second tab |
| `snake.html` | Snake & Candy (this used to be `index.html`) |
| `wuzzle.html` | Wuzzle, the word game |
| `hush.html` | Hush, the first-person horror game |

⚠️ **Upload all five together.** Snake has *moved* — if you upload the new
`index.html` without `snake.html`, the hub's Play button will 404.

> 📌 **Upload this file to your GitHub repo** (same place as `index.html`).
> Then it lives with the project forever, and next time we work together I can
> read it straight from the repo and pick up exactly where we left off.


> 🆕 **Latest: Hush Round 14 — a new building every game, and a real
> jumpscare.** Upload `hush.html` and this `ROADMAP.md`.

> 📱 **Snake & Candy is ready for the App Store.** Upload `snake.html`,
> the new `privacy.html` and this `ROADMAP.md`. The iPhone app project is in
> `snake-candy-ios.zip` (not for GitHub Pages — keep it on the Mac).

## 📱 Snake & Candy → App Store

**Changed in `snake.html`** (website and app both get these):

| Change | Why |
|---|---|
| Hero skins renamed: Blaze Bot, Storm Hammer, Web Slinger, Big Smash, Sky Guardian, Tiny Titan | Apple rejects Marvel / DC names. Internal keys unchanged, so saved unlocks still work. |
| ⏸ Pause button in the game | Pausing was Space-bar only, and phones don't have one |
| Auto-pause when you leave the app | Coming back to a dead snake after a phone call |
| Vibration on eat, crash, power, win and lose (+ on/off in Settings) | Feels like a phone game, and is a native feature Apple looks for |
| Notch and home-bar safe areas | Nothing hides under the camera cut-out |
| No text selection or copy menu on long press | Stray long-presses mid-game |
| Clear message if you try online play with no internet | It used to sit on "Setting up room…" forever |
| "Back to KanDe Bros" link hidden inside the app | There's no hub page in the app |

**New `privacy.html`** — Apple needs a privacy-policy link. Fill in the email
address before uploading.

**`snake-candy-ios.zip`** — the Xcode project (Capacitor 8). Bundle ID
`com.kandebros.snakecandy`. PeerJS is bundled inside so the app opens offline.
`APP-STORE-STEPS.md` inside it has every step and all the listing text.
To update the app after changing `snake.html`: `node copy-game.js
path/to/snake.html`, then `npx cap sync ios`.

**Tested:** 26 checks on both the website file and the app copy — no
trademark names on screen, keys unchanged, pause and auto-pause, vibration
for each event (including player 2 in split screen), the off switch, the
offline message, the hub link hidden only in the app.

---

## 🏷️ The About page

A second tab across the top of the site: **ALL ABOUT KANDE BROS**
(`about.html`).

It covers what the three games are, and how they're built — one file per game,
nothing downloaded, online play that goes device-to-device with no server, and
the fact that everything is tested before anyone plays it. It's honest about the
bugs, too: the Hush door code that could never appear, the renderer that ran at
7 frames a second, and the 1934 dictionary in Wuzzle.

**Deliberately, there is nothing personal on it** — no names, no age, no school,
no town. It's a public page, so it's about the games and the making, and it's
signed *Made by KanDe Bros*. There's a test that fails if a personal name or
anything identifying ever creeps in.

**Every number on the page is checked against the code.** `abouttest.js` decodes
Wuzzle's dictionary and counts it (64,783), counts the skins, trails, fruits,
floors and tapes in the actual game files, verifies there isn't a single image
or sound file anywhere on the site, and confirms every link points at a file
that exists. If a number on the page ever stops being true, the tests fail.

---

## ✅ Built and waiting to go live

**The original game**

- Snake eats candy, score goes up
- 1 player · 2 player same device · 2 player online with a room code
- On-screen arrow buttons

**Round 1 — controls and looks**

- **Swipe to steer** — up, down, left, right, anywhere on the board
- **Four speed levels**: 🐌 Easy · 🙂 Medium · 🔥 Hard · 💀 Insane (Easy is the default)
- **Arrow buttons beside the board** on iPads and laptops, so nothing scrolls
- **Realistic snake** — one smooth connected body, tail tapering to a point,
  eyes facing the way you're going, a flicking tongue, X eyes when you crash,
  and it **glides** between squares instead of jumping
- **Bigger map**
- Pause overlay, gently pulsing fruit

**Round 2 — many players**

- **Up to 6 players online.** Lobby with a room code; everyone gathers, the host
  presses Start
- **The board grows with the crowd** — 30×30 for 1–2 players, 36×36 for 3–4,
  40×40 for 5–6
- Scoreboard across the top; final standings with a 👑 for the winner
- Last snake alive wins. If everyone crashes together, highest score wins

**Round 3 — fruit and colours**

- **Five kinds of fruit**, several on the board at once (3, plus one per player)

  | Fruit | What it does |
  |---|---|
  | 🍬 Candy | +10 points, grow by 1 |
  | 🍒 Cherry | +25 points, rarer |
  | 🍌 Banana | Shrinks you by 3 — an escape hatch when you're huge |
  | ⚡ Lightning | You move ~1.8× faster for 5 seconds |
  | ❄️ Ice | Slows *everyone else* to ~0.55× for 5 seconds |

- **Pick your own colour** — 6 to choose from, taken ones grey out
- **Your name** on the scoreboard
- Snakes glow while a power-up is active, so you can see who's affected

**🏆 Path of Prey — reward track**

Rewards unlock as your **total score across every game ever** climbs. Twelve
rewards in total. Progress is saved on your device and never resets.

The first ten alternate skin/trail, so you get something new every 100 points
rather than waiting ages for the first trail. Then there's a long gap to the
**legendary** pair. They're **separate slots** — you can wear Hulk with a
rainbow trail, or the Hacker skin with the Hacker trail once you've earned both.

| Points | Reward | Kind | Look |
|---|---|---|---|
| 100 | ⚡ Lightning Trail | Trail | Forked bolts with a white-hot core and blue halo, flickering |
| 200 | 🤖 Iron Man | Skin | Red and gold, pulsing arc reactor on the head |
| 300 | 🌈 Rainbow Trail | Trail | One continuous glowing ribbon, colour shifting along it |
| 400 | 🔨 Thor | Skin | Silver and blue, lightning bolt on the head |
| 500 | ☠️ Poison Trail | Trail | Gas clouds that billow outward, fade in fast and out slow |
| 600 | 🕷️ Spider-Man | Skin | Red with dark blue webbing across the body |
| 700 | 💨 Dirt Trail | Trail | Clods + fine dust sprayed backward, tumbling and settling |
| 800 | 💚 Hulk | Skin | Green with purple bands, drawn 18% chunkier |
| 900 | 🦸 Superman | Skin | Blue and red with a diamond emblem |
| 1000 | 🐜 Ant-Man | Skin | Dark red, drawn at 66% size — genuinely tiny |
| **2750** | 💻 **Hacker Trail** | Trail | 🟢 **LEGENDARY** — streams of code shed off the tail, every glyph re-rolling as it fades |
| **3000** | 💻 **Hacker** | Skin | 🟢 **LEGENDARY** — near-black body, neon green, a terminal screen on the head with a blinking cursor |

**Classic** skin and **No Trail** are free from the start.

Notes:

- **Trails are cosmetic. Skins are not any more** — six of them carry an
  ability (see below). Ant-Man's *passive* look is still cosmetic; he only
  actually phases while SHRINK is active.
- Trails are drawn from each device's own copy of the game, so they cost
  **nothing** in network traffic even with six players.
- Particles are capped at 80 per snake and expire on a timer, so they can't pile
  up and slow the game down. Measured steady state: lightning 6, rainbow 35,
  poison 38, dirt 57, hacker 39.
- The Hacker **skin** uses the key `hacker`; the Hacker **trail** uses
  `hackertrail`. They must not share a key — skins and trails are looked up
  separately today, but one id meaning two things is a trap.
- **The physics is top-down.** An early version had dirt falling and poison
  rising, which looked wrong because the camera looks straight *down* at the
  board — there is no "down" on screen for things to fall toward. Dirt now
  sprays backward from the tail and skids to a halt with friction; poison
  spreads outward like a real cloud.
- Several players can wear the same skin online. Your chosen colour is drawn as
  an **aura around your snake** so you can always find yourself.
- In same-device 2P the **better** of the two scores counts. Online, only your
  own snake's score counts — not the winner's.
- **Pacing** (simulated): first reward in game 1–3, Ant-Man around game 13–20,
  then a long climb — the Hacker pair lands somewhere around game **25–60**
  depending on how well you score. That gap is deliberate: it's the legendary
  tier. If it feels too far, lower the two `unlockAt` numbers.
- The first ten rewards sit on a neat 100-point grid; the legendary two do not
  (2750 and 3000). The progress bar measures from the **last reward you passed
  to the next one**, so it fills smoothly across the big gap instead of sitting
  full for twenty games.
- ⚠️ The hero names are trademarks of Marvel and DC. Fine for a personal
  project. To change them, edit the `name` fields in the `SKINS` list near the
  top of the file — nothing else depends on them.

### 🎮 Console-style menus

The menu used to be one long panel with everything stacked on it — speed,
colour, name, mode, bots, rewards, play buttons. It's now **seven separate
screens**, the way a console game does it.

```
HOME  ─┬─ ▶ PLAY        game mode · bots · 1P / 2P
       ├─ 🌐 ONLINE      create or join a room ─→ LOBBY
       ├─ 🎨 CUSTOMISE   name · colour ─→ 🏆 PATH OF PREY
       └─ ⚙️ SETTINGS    speed · key list
```

- Home shows a **profile strip**: your name, total points, how many of the 12
  rewards you have, and your equipped skin.
- Every sub-screen has a **◀ BACK** button and slides in from the right.
- **Back uses a stack**, so Home → Customise → Path → Back lands you on
  Customise, not Home. Getting that wrong is the classic menu bug.
- Squarer panels, uppercase spaced lettering, and a left accent bar that lights
  up on hover.

> ⚠️ The opening screen is set by calling `showPanel('mainMenu')` in code, not
> by trusting the `hidden` classes in the markup. That call has to be the **last
> line of setup** — `SCREENS` is declared further up, so calling it any earlier
> hits the temporal dead zone and the whole game fails to start.

### ✕ Quitting

There's a **✕ Quit** button under the board in every mode (or press **Escape**).

- **Two taps.** The first turns it red and asks "Really quit?"; a second within
  three seconds actually leaves. After three seconds it goes back to normal.
  Stops a stray thumb ending a good game.
- **You keep every point you scored.** It banks toward your Path exactly as if
  you'd crashed, and the results screen shows what you earned — including any
  reward you just unlocked.
- **Host quits** → everyone is told "The host ended the game" and taken to the
  results. Nobody is left staring at a snake that has quietly stopped moving.
- **Guest quits** → the host and everyone else carry on; the leaver's snake
  stays on the board but stops steering.

> ⚠️ The armed state is tracked with a **boolean**, not just a timestamp. Using
> `if (quitArmedAt)` looked fine but a clock reading of exactly `0` is falsy, so
> the second tap silently re-armed instead of quitting.

### ⚡ Skin abilities

Six skins now have a power. One button under the board (or press **H**), and
**every ability shares a 15 second cooldown**.

| Skin | Ability | What it does |
|---|---|---|
| 🔨 Thor | **HAMMER** | A hammer orbits your head for 3.5s at 2.6 squares out. Any snake whose head enters its 3×3 zone dies. Never hurts you. |
| 🔆 Iron Man | **LASER** | Instant beam straight ahead, up to 12 squares. Kills the **first** snake it touches, then stops — no wiping a whole row. |
| 🕸️ Spider-Man | **WEB** | For 6s, hitting a wall doesn't kill you — you web it and slingshot 90°. Other snakes still kill you. |
| 👊 Hulk | **SMASH** | Instantly eats **every fruit within 4 squares**, points, growth, power-ups and all. |
| 🐜 Ant-Man | **SHRINK** | For 5s you shrink and phase through other snakes, both ways. Walls and your own body still kill you. |
| 💻 Hacker | **HACK** | Steals a random 10–30 points. |

🦸 **Superman has no ability yet** — still purely cosmetic. Classic doesn't either.

**Everything is host-authoritative.** A guest pressing the button only *asks*;
the host checks the skin, the cooldown and whether you're alive before allowing
it. Tested: 3000 spammed requests in three seconds land exactly one use, for
every ability.

> ⚠️ **The guest must ask unconditionally.** An early version had the guest
> check its own copy first and bail out if it thought it had no ability — so
> any drift in the guest's local picture produced a completely dead button with
> no feedback. The host re-checks everything anyway, so the guest has no
> business refusing. Don't reintroduce that check.

### 📊 How balanced is it? (simulated, 300 rounds, 6 players)

The answer changes completely with skill level, which was the surprise:

| Skin | Win % vs **weak** players | Win % vs **skilled** players |
|---|---|---|
| 🕸️ Spider-Man | **53%** 🚨 | 11% |
| 🔨 Thor | 13% | **33%** 🚨 |
| 🐜 Ant-Man | 11% | 20% |
| 🔆 Iron Man | 7% | 15% |
| Classic | 10% | 12% |
| 👊 Hulk | 6% | 9% |

*(a fair share would be ~17% each)*

- **Spider-Man is a beginner's crutch.** 93% of deaths among weak players are
  wall crashes, and WEB removes those for 6 seconds out of every 15. Against
  players who don't hit walls anyway, it's the *weakest* ability.
- **Thor is the opposite** — useless against players who are already crashing,
  dominant once everyone survives long enough to cluster together.
- Kill abilities cause **7% of deaths among weak players, 29% among skilled
  ones**. So it doesn't become a pure fighting game, but it's a real factor.
- Hulk's SMASH is the weakest overall — it only scores points, and points only
  break ties.

**If you want to even it out**, the knobs are all near the top of the file:

- Thor too strong → shorten `duration` (3500), shrink `HAMMER_RADIUS`, or make
  the hammer kill only on an exact square instead of 3×3.
- Spider-Man too strong for beginners → cut WEB `duration` from 6000 to ~3000.
- Hulk too weak → raise `SMASH_RADIUS` from 4, or give him a second effect.
- Everything too chaotic → raise `ABILITY_COOLDOWN_MS` from 15000.

⚠️ These numbers come from **simulated** players, not real ones. Treat them as a
rough guide — the honest test is six actual humans.

### 🤖 Bots and team modes

**Game mode** and **Computer players** pickers sit on the main menu.

| Mode | Snakes | How it works |
|---|---|---|
| Free for all | you + 0–5 bots | Last snake alive wins |
| 1 v 1 | 2 | Two teams of one |
| 2 v 2 | 4 | Two teams of two |
| 3 v 3 | 6 | Two teams of three |

- **Empty seats fill with bots automatically** in team modes. Play 3v3 on your
  own if you like — you get five bots.
- Humans are dealt out **alternately**, so two friends land on opposite teams
  rather than both on one side.
- **Team colour beats personal colour.** In team games the glow around your
  snake shows 🔴 Red or 🔵 Blue, because which side someone's on matters more
  than which colour they picked.
- **No friendly fire.** Thor's hammer skips teammates and Iron Man's laser
  passes straight through them to hit the enemy behind. You *can* still crash
  into a teammate's body — that's just part of the game.
- A team is out when all its snakes have crashed. If both teams fall on the same
  tick, the higher **team total** wins.
- Bots get **random skins**, so they use abilities too. They obey the same 15
  second cooldown as you — tested.

**Bot difficulty**

| Level | How it plays |
|---|---|
| 🙂 Easy | Wanders, makes a mistake about a third of the time, rarely uses abilities |
| 😐 Medium | Chases the nearest fruit, avoids danger, uses abilities sensibly |
| 😈 Hard | Also runs a flood-fill to check it isn't sealing itself into a pocket, and uses abilities aggressively |

### 📊 How hard are the bots really? (simulated 1v1, 150 rounds)

Modelling "you" as a beginner who misreacts half the time:

| Bot level | You win | Your score | Bot's score |
|---|---|---|---|
| 🙂 Easy | **51%** | 156 | 206 |
| 😐 Medium | **13%** | 190 | 354 |
| 😈 Hard | **8%** | 179 | 371 |

- **Easy is a genuinely fair match** for a beginner — near enough a coin flip.
- **Medium already wins 87% of the time**, and Hard is only a little above that.
  The big jump is easy→medium, not medium→hard.
- The bots aren't cheating to do it. They see exactly what you see and share
  your cooldowns; they're just consistent. The flood-fill is what stops Hard
  bots trapping themselves, which is how most snake bots die.

If Medium feels brutal, raise its `mistake` value (0.12) in `BOT_LEVELS` near
the top of the file — that one number is most of the difficulty.

---

# 🔤 WUZZLE

A Boggle-style word game. Trace words through a 4×4 grid of letters before the
clock runs out.

**Rules** (real Boggle)

- Drag through **touching** letters — sideways, up, down or diagonally
- No square twice in the same word · 3 letters minimum
- **Qu** is one square but counts as two letters
- **Points = letters − 2.** 3 letters = 1, 4 = 2, 5 = 3, 6 = 4, and so on.
  Every extra letter is worth one more point
- **If two players find the same word, nobody scores it.** That's the real rule,
  and it's what makes the game about finding words others won't

**Scoring**

`points = letters − 2`, so 3→1, 4→2, 5→3, 6→4, 7→5, 8→6…

Boggle's real ladder is 1/1/2/3/5/11, which jumps around and is hard to explain.
The linear rule is easier to hold in your head and always rewards a longer word.

Side effect worth knowing: **scores are about 40% higher** than before, because
4-letter words (the most common kind) went from 1 point to 2. That makes texture
packs unlock faster:

| | first pack | all seven |
|---|---|---|
| beginner (~5 pts/round) | round 3 | round 17 |
| decent (~15 pts/round) | round 2 | round 8 |
| strong (~30 pts/round) | round 2 | round 3 |

If a strong player getting everything in three rounds feels too quick, raise the
`unlockAt` numbers in `THEMES` — they're the only thing that would need changing.

**Board sizes** (Solo → Board size, or Settings for the default)

| Size | Squares | Words hiding on it | Feel |
|---|---|---|---|
| 3 × 3 | 9 | ~69 | Quick. Extra vowels in the dice, or a small board starves |
| 4 × 4 | 16 | ~187 | Classic Boggle |
| 5 × 5 | 25 | ~413 | Big Boggle — far more to find |

- Each size uses a **real dice set**: the standard 16 for 4×4, the Big Boggle 25
  for 5×5, and a 9-dice set picked from the 4×4 dice with the vowel share
  raised to 46%.
- **Duds are rejected.** A raw random roll produced a 3×3 board with a *single
  word* in testing. Boards are now re-rolled until they clear a minimum (25 / 70 / 150 words). Solving costs under 5ms, so it's free.
- Online, the **host's size applies to everyone**. Guests are only sent the
  letters and work the size out from how many there are, so the two can never
  disagree.
- Tiles and gaps resize per board, so 5×5 still fits without scrolling.

> ⚠️ **A crash this caused.** `rollPlayableBoard()` rolled a board at the new
> size but solved it against the *old* neighbour map — so choosing 5×5 while the
> game was on 4×4 crashed on Start. Fixed at the root, and `solve()` now works
> the grid out from the board it's handed rather than trusting the current size.

**Modes**

- **Solo** — 1, 1½ or 3 minutes, then it shows you every word you missed and
  what percentage of the board's points you got
- **Online** — up to 8 players on the **identical board**, racing the same
  clock. Live "words found" counts while you play, full scores at the end

**The dictionary — 64,783 words**

Two sources merged:

1. A classic English word list, trimmed to words with real-world usage
2. The **most common 60,000 words from modern sources** — web, subtitles, news

> ⚠️ **Why the second source exists.** The first version used only the classic
> list, which is built from a **1934 dictionary**. It rejected `YAY`. And `YUP`,
> `OOPS`, `DUH`, `MEH`, `YIKES`, `HMM`, `OKAY`, `NAH` — plus `EMAIL`, `ONLINE`,
> `WEBSITE`, `BLOG`, `APP`, `EMOJI`, `SELFIE`, `TACO` and `SUSHI`. None of them
> existed in 1934. Lowering the frequency cutoff would not have helped: the
> words simply weren't in the book. It needed a modern source, not a looser
> filter.

**Keeping it clean.** Rude words are blocked by **generating inflections from
stems** rather than listing spellings by hand. The hand-written list missed
`SHITE` (stem + "e") and `CRAPPY` (doubled consonant) — English doubles the final
consonant before a vowel suffix, so the generator does too. 2,088 forms blocked
from 56 stems.

Matching is **exact-word, never substring**, so CLASS, GRASS, ASSIST, TITLE,
COCKPIT, PEACH and PUPPY are all untouched — verified by test.

Ordinary words like KILL, DEAD, BLOOD and GUN are left in. They're normal
English and appear in any book.

**Things worth knowing**

- Boards use the **real 16 Boggle dice**, not random letters. Random letters
  give unplayable consonant soup; these average ~86 findable words per board,
  and the worst of 50 test boards still had 23.
- The **host re-checks every word** a guest claims — that it's real, and that it
  can actually be traced on that board. A guest can send anything.
- During play only *counts* go over the wire, never the words themselves —
  otherwise you could read your opponents' answers off the network.

---

## 🐞 Bug sweep

A pass over both games looking for anything broken. Four real bugs found, all in
Wuzzle — Snake came through clean.

| Bug | What went wrong |
|---|---|
| **Quitting wiped your points** | Wuzzle threw away everything you'd scored when you left mid-round. Snake had always banked it. Now both do. |
| **Stale word counter** | `updateScore()` rebuilt a `<span id="foundCount">` that already existed in the markup — so the page had **two elements with the same id** and the original sat on "0 words" forever. |
| **"New pack!" banner shown twice** | A guest's results screen redraws (once waiting, once when the host's tally lands), and the unlock banner reappeared each time. |
| **Host tallied too early** | The host added up the instant its own clock hit zero. Guests' clocks start when the "start" message lands, so a word sent in the final moment could miss the count. The host now waits 700ms. |

Also clarified confusing wording: the results screen said "+3 to your total"
next to a table showing 2. Those are different numbers on purpose — pack
progress counts **your own words**, the match score applies the duplicate
cancellation — so it now reads "+3 towards texture packs".

**Two new test suites came out of this:**

- `wzonline.js` — boots **two (and three) complete copies of Wuzzle** wired by a
  fake network, and plays a real match: same board for everyone, words traced by
  dragging, duplicates cancelling, cheat attempts rejected, host leaving. This
  path had never been tested end to end.
- `structuretest.js` — checks all three pages for duplicate ids, unbalanced CSS,
  elements the code reaches for that don't exist, broken links, and ids created
  in JavaScript that clash with the markup. That last check is what would have
  caught the `foundCount` bug on day one.

> ⚠️ Both scanners produced **false alarms** first time by reading ids out of
> comments, CSS selectors and template strings. They now strip `<script>`,
> `<style>` and comments before looking. A test that cries wolf is worse than no
> test.

---

# 🔦 HUSH

A first-person horror game. You're locked in a toy factory; something is in
there with you.

**Four puzzles, in order**

1. **The power** — find 3 fuses, start the generator. Opens the first door.
2. **The circuit** — two terminals behind wire. Needs the Reacher.
3. **The code** — a 4-digit code split across two notes. Opens the office door.
4. **The shutter** — three levers, and the order matters. A note has it.

**How it's built**

No 3D library. It's a **raycaster** — for each of 480 screen columns it walks a
ray through the grid until it hits a wall, and draws that column at a height
based on distance. Same technique as the original Wolfenstein. That means:

- **Nothing to download** beyond the page itself
- The maths is **testable** — 720 rays cast from two positions all land on a
  wall, none escape the building, none run forever
- It runs on anything, including an old iPad

**The monster** hunts by **sound**. Walking is heard from ~3.5 cells, running
from ~9, and it sees ~11 cells if nothing's in the way. It finds you with a
breadth-first search over the grid, re-planned about three times a second.
Walk when it's close.

**The map is generated, not hand-drawn.** My first attempt was drawn by hand and
was badly broken — of the things you need, almost nothing was reachable. It's
now built as four zones stacked up the building, each sealed by one door, with a
perfect maze carved inside each zone so everything within is guaranteed
reachable. A test walks the whole building at every stage and checks both that
you *can* reach what you need, and that you *can't* reach the next puzzle early.

**Scares.** Four settings: **Mild** (no jumpscares at all), **Spooky** (the
default), **Tense**, and **Nightmare**. No blood, no gore at any of them — the
monster is a patchwork toy, not a person. Getting caught keeps your progress:
doors you opened stay open.

**Controls** work both ways — WASD + mouse-look on a laptop, on-screen stick and
drag-to-look on a tablet.

---

## 🆕 Round 4 — fullscreen, realism, endless

Three things you asked for, all in Hush.

### ⛶ Fullscreen — the game actually fills the screen

A **Fullscreen** button under the view, and the **F** key on a keyboard.

The first version had a real problem: it made the *browser* go fullscreen, but
the game stayed a small 480×300 box floating in the middle of a big black
screen. Not much use. It now does two separate things:

1. **Big-screen mode** — our own layout that makes the game fill the entire
   screen. This is just CSS, so it **works on every device**, including iPad
   Safari, which has no fullscreen API for web pages at all.
2. **Real fullscreen** — asked for as a bonus, to hide the address bar and tabs
   on computers that support it.

Press Esc and it drops out of both, so you're never left with a giant view and
no way back.

**The picture is reshaped to match your screen.** The canvas used to be locked
to a 16:10 shape. It now measures the actual screen and rebuilds its buffer to
the same proportions, so nothing is stretched on a widescreen laptop, an
ultrawide monitor, an iPad or a phone. Tested at six different screen shapes:
the picture is always within 2% of the screen's shape.

A wider screen **shows more to the left and right** rather than stretching what
was already there — and a wall the same distance away fills exactly the same
share of the screen on every device, which is what stops the world looking
warped. Held upright, a phone gets a gentle "turn your phone sideways" hint.

**It doesn't get slower when it gets bigger.** Filling a 1080p screen the naive
way would be fourteen times the drawing work. Instead the game draws at most
240,000 pixels and lets the screen stretch them — and if frames still take too
long (an older iPad), it **quietly drops the detail further and raises it again
when there's room**. Measured filling a laptop, a 1080p screen and an ultrawide:
7–9ms a frame, all well inside budget.

### 🧱 Everything is more realistic

The old renderer drew each column as one flat block of colour. It now draws
**real pixels**:

| Before | Now |
|---|---|
| Flat coloured columns | **Textured walls** — brick courses, mortar, grime |
| Plain grey floor band | **Perspective floor and ceiling**, cast per row |
| Even lighting | **A flashlight cone that flickers** and falls off with distance |
| Fixed horizon | Horizon **moves with your head-bob** as you walk |

All the textures are **drawn by code**, not downloaded — the page still has no
image files at all, so it loads just as fast.

> ⚠️ **This nearly shipped unplayable.** The first version called two maths
> functions on *every one of ~150,000 pixels, every frame* — it ran at about
> **7 frames a second**. Unusable on your iPad. Each texture is now
> pre-darkened into 64 brightness copies once at startup, so drawing a pixel is
> a single lookup instead of a pile of multiplications. That took it from
> **141ms a frame to 12ms** — about **11× faster**, comfortably smooth. There's
> now a test that fails if a frame ever creeps back over 40ms.

### 🧸 Round 6 — the factory, the story and the Reacher

The building is now a real place with a real story, told the way toy-factory
horror games tell it — but with **our own factory, our own monster and our own
plot**. None of it is borrowed.

> **Why not just copy Poppy Playtime?** Because Huggy Wuggy, Poppy and the
> GrabPack belong to MOB Games, and this site is going on the public internet
> under your name. What we've done instead is use the same *ingredients* —
> abandoned toy factory, mascot horror, collectible tapes, a reaching tool —
> which is exactly how Poppy Playtime was built on top of the horror games
> before it.
>
> ⚠️ **The Snake skins have the same problem.** Iron Man, Thor, Spider-Man,
> Hulk, Superman and Ant-Man are Marvel and DC characters. Worth renaming
> before the site goes live — the abilities can stay exactly as they are.

**The place: Hushabye Toy Co., est. 1961, abandoned 2014.** It made the
*Hushables* — soft friends who sit up all night so children can sleep. The
flagship was **WINK**. The slogan was *"Wink never sleeps — so you can."*

**Six floors, and each is locked.** The map went from 25×25 to **33×61**:

| Floor | What's on it | What lets you leave |
|---|---|---|
| 1 · Reception | Mascot statues, the visitor tape | *(open)* |
| 2 · The Sewing Floor | 3 fuses, the generator, WINK | ⚡ power door |
| 3 · Stuffing & Filling | **The Reacher**, two caged terminals | 🔌 electric door |
| 4 · The Playtest Room | The door code, the lever order | 🔑 keypad door |
| 5 · Containment | Three levers | 🚪 the shutter |
| 6 · The Loading Bay | The way out | — |

Every floor is painted differently — walls, floor and ceiling are tinted per
zone — so you always know where you are, and the HUD names the floor you're on.

### 🎚️ Each difficulty is properly harder

The higher you go, the less the minimap and WINK radar can be trusted, the
foggier the map gets, and the harder the jumpscare hits.

| | 😌 Spooky | 😨 Difficult | 💀 Hellish | 😈 Nightmarish |
|---|---|---|---|---|
| **Objective marker** | exact | within 1½ squares | within 3 | within 5 |
| **Minimap fog** | none | light | heavy | thick |
| **WINK radar** | live, exact | every 1.2 s, ±2 squares | every 2.5 s, ±4, drops out 15% | every 4 s, ±6, drops out 35% |
| **Radar distance** | "6 away" | "6 away" | "close / nearby / far off" | "close / nearby / far off" |
| **Says if WINK is hunting** | yes | yes | yes | **no** |
| **Jumpscare** | none | gentle | full | brutal |

On the harder levels the markers become soft glows ("somewhere round here")
instead of points, and the error **holds still for nine seconds, then
shifts** — so it doesn't jitter, and you can't average it out by watching.
Murky blotches drift across the map with a little static.

**The jumpscares, by level:**
- **Difficult — gentle (1.5 s):** two eyes in the dark, one heartbeat, then it
  slowly *rises* up out of the black, growls, and sinks away. No lunge, no
  shaking, no flash, no screech.
- **Hellish — full (2.3 s):** the full lunge-and-frenzy from before.
- **Nightmarish — brutal (3.6 s):** the eyes, a racing heartbeat… then the
  eyes go out and everything goes silent. A two-frame flash of the face in
  negative. Then it lunges, frenzies, pulls back into the dark — and comes
  **again, bigger**, with the whole picture flipping to negative on impact,
  harder shaking, a louder second screech, wilder tearing and more stuffing.
  The set dies with **GOODNIGHT** in the static.

Still creepy-toy, never gory.

**Tested:** every setting gets worse level by level; markers never further
off than their limit and never into another floor; markers hold still then
move; the radar holds each reading for its full interval, is never further
off than its limit, and drops out at the right rate (2,000 readings per
level); Nightmarish never says "hunting", never shows a number, and does
lose signal. Every frame of all three scare styles, all three faces.

### 📡 A tracker for WINK

The minimap now shows where WINK is:

- **Same floor:** a red dot. Dull red while it wanders; brighter with a
  pulsing ring when it has **heard** you; bright, bigger and pulsing fast when
  it's **hunting** you.
- **Another floor:** a red arrow on the top or bottom edge of the map.
- A red line under the map says what it's doing and how far away it is —
  *"WINK · 14 away"*, *"WINK heard something · 8 away"*, *"WINK is hunting
  you · 5 away"* (that one flashes), or *"WINK is downstairs"*.

Distance is in squares, straight-line — through walls, so "3 away" can still
be a long way round.

### 🗺️ A minimap that only shows the next objective

Top right, under your items. It shows **the floor you're on, where you are
(with an arrow for the way you're facing) and where the next thing you need
is** — a pulsing amber marker — and nothing else. No corridors, no WINK: you
still find your own way there in the dark. A label under it says what it is
("Next: fuse").

| Objective | Marked |
|---|---|
| Power | the fuses you haven't picked up, then the generator |
| Circuit | the Reacher, then whichever terminals aren't bridged yet |
| Code | the code notes you haven't read, then the keypad |
| Shutter | the lever note if unread, then **all three** levers — never the order |
| Escape | the way out |

If the thing you need is on another floor, it marks the way up or down
instead ("↓ generator is downstairs"). Hidden in Endless mode.

**Also fixed:** the button prompt said **"Pull the lever"** for tapes, cages,
the Reacher, terminals and TVs. Each now says what it does.

### 🎚️ Scare level is now **Difficulty**

Settings and the menu say **Difficulty**, and the four levels are renamed:

| Was | Now |
|---|---|
| 😌 Mild | 😌 **Spooky** (easiest) |
| 😨 Spooky | 😨 **Difficult** |
| 😱 Tense | 💀 **Hellish** |
| 💀 Nightmare | 😈 **Nightmarish** (hardest) |

Only the names changed — each level plays exactly as before, and the saved
setting carries over. (Inside the code they keep their old names.)

### 🎲 Round 14 — a new building every game, and a jumpscare that moves

**A different factory every time.** Every new game carves six new floors.
Same puzzles — fuses, generator, Reacher, terminals, code, levers, shutter —
but the corridors and where everything sits are different, so you can't learn
the route. Being caught and pressing Try Again keeps the same building, so your
progress still counts. **Settings → The building** switches back to the
classic layout (🏭) if you want to learn one map.

How a building is made sure to be playable:
- Each floor is a maze where every square reaches every other, with about nine
  extra gaps knocked through so you can double back and lose WINK.
- Floors join through one gap each: open from Reception, then the power door,
  electric door, keypad door and shutter.
- Machines, TVs, cages, terminals and statues are set into walls that face
  exactly one square, so each looks into its own room.
- WINK and the way out start as far as possible from where you arrive.
- Pickups go mostly in dead ends, spread out.

**Tested:** 400 random buildings checked — every one different, every floor
has what it needs, nothing reachable before its door, levers in separate
columns, notes on the right floors, loops in every building. Then a **full
playthrough on the real game** — fuses to exit, all six tapes — on 15 random
buildings. If a building ever failed to generate, the game quietly falls back
to the classic one.

**The jumpscare is now a whole sequence**, timed to sound:

| Stage | What you see | What you hear |
|---|---|---|
| 1 · Eyes | Black screen, a dying torch, two button eyes light up and blink | two heartbeats, a slow breath in your ear |
| 2 · Lunge | It comes at the camera with motion smear and a white hit-frame | silence, then the screech |
| 3 · Frenzy | Right on the glass: jaw snapping, felt paws grabbing the sides, stuffing bursting out, picture tearing, red/blue split, scanlines | the jaw snapping in time |
| 4 · Off | The screen collapses to a line and a dot, like an old TV | a hiss, then a pop |

**Three ways in**, picked at random: straight down the middle with its head
twisting, upside down from the ceiling flipping the right way up, or round
the edge of the screen. Three colourings on top of that.

Lengths: Spooky 1.9s, Tense 2.3s, Nightmare 2.9s (with a red pulse).
**Mild still shows no face at all.** Still creepy-toy, never gory: buttons,
felt, stitches and stuffing — no blood.

**Fixed: seeing through walls.** The collision only checked the one point
straight ahead of you, so at the *corner* of a wall you could walk right up
to its edge — the camera ended up inside the wall and you saw into the next
corridor. You're now a small square (half a cell across) and all four of its
corners have to stay out of walls, so the camera never gets closer than a
quarter of a cell to anything solid. You still slide along walls rather than
sticking. A test walks 240,000 random steps pushing into corners: before the
fix the eye got to **0.001** of a wall, now never closer than **0.25**.

### 🧱 Round 13 — a real concrete floor

The floor was 64×64 of random noise with a grid drawn on it. It's now a proper
**256×256 concrete slab** — four times the detail, on the surface you spend the
whole game looking at.

What's in it: big damp patches, general cloudiness, fine grain, **aggregate**
(the pale and dark chips of stone in the mix), **expansion joints** forming a
grid of slabs, faint **drag marks**, and **hairline cracks**. All generated —
still no image files.

**The hard part is that it has to tile.** The same square is repeated across
the whole factory, so:

- every layer of noise **wraps around the edges**, giving no seam. Measured: the
  step across the join is *smaller* than the average step inside the texture.
- anything that makes a **recognisable shape** is kept deliberately weak. My
  first attempt had a big branching crack in it — and the moment I looked at it
  tiled 3×3, the same crack was staring back from all nine squares. Cracks are
  now short and faint, big blotches are damped right down, and the detail lives
  in the grain instead. Measured: grain variation 14.1 against big-shape
  variation 2.1.
- one slab covers **three squares**, not one, so the pattern doesn't restart at
  every step. The texture coordinates come from where a square sits in the
  world rather than from the square itself.
- each floor of the building **tints the same concrete** a different colour —
  six materials, one texture.

> ⚡ **Two performance problems, both found by measuring rather than guessing.**
>
> **1.** Generating it pushed the game's startup from ~200ms to **2.8 seconds**.
> The noise was hashing four times per pixel per octave — about 2.9 million
> hashes. Each octave is now built as one whole array in a tight loop, and the
> big slab is only made **if the 3D engine actually starts**, and made **while
> the menu is on screen** so pressing PLAY never stutters.
>
> **2.** While fixing that I found the test harness runs code **about 14 times
> slower** than a browser does — the same loop takes 12ms natively and 172ms
> inside the sandbox. So every "milliseconds per frame" figure in this file is
> a pessimistic one. Worth knowing before optimising something that was never
> actually slow.

**`floorlab.html`** is a little preview page that renders the floor on its own,
tiled 3×3 to check for seams, and in perspective. It runs the **exact code**
lifted out of the game, so what it shows is what you get.

### 🧊 Round 12 — Hush is properly 3D

Hush was a **raycaster** — the Wolfenstein trick, where flat columns are drawn
at a height based on distance. It looks 3D but it isn't: no real geometry, no
looking up or down, and every object is a flat cut-out that spins to face you.

It now runs on **real 3D** (WebGL, via Three.js).

**The important part: the game didn't change.** The renderer is ~776 lines of
the 3,100. The other ~2,364 — six floors, the puzzles, the Reacher, the tapes,
WINK's four moods, the whispers, the music box — don't care how anything is
drawn. Of 96 test sections, 78 carried over untouched.

**What's new on screen**

| | Before | Now |
|---|---|---|
| Rooms | flat columns, fixed height | real geometry, ceilings 1.45 cells high |
| Looking | left and right only | **up and down too** (mouse, drag, or R/V/C) |
| Torch | a shaded cone faked in maths | a **real spotlight that throws moving shadows** |
| Objects | flat cut-outs facing you | solid models you can **walk around** |
| WINK | a drawing | a **jointed model** — same walk cycle, now with real depth |
| The dark | a painted-on vignette | **fog**, thickening as your fear rises |

**How it's kept fast.** Only wall faces that something can actually see get
built — 1,914 instead of 4,000+ — and they're **merged into one mesh per
texture** rather than one per wall. The existing procedural textures are handed
straight to the graphics card, so there are still no image files.

**The old engine is still there.** If a device can't do WebGL, or the graphics
card falls over mid-game, it **drops back to the raycaster** and carries on
rather than showing a black screen. Both paths are tested.

### 🧪 Testing 3D without a graphics card

The trick was splitting it in two. `buildSceneSpec()` turns the map into a
**plain list** of walls, floors, fixtures and props with real coordinates — no
Three.js anywhere near it. That list is just numbers, and numbers can be
checked on a test runner with no GPU at all.

For the rest, `glstub.js` is a **stand-in for Three.js** that records every
shape the game builds and where it puts it. `gltest.js` then checks 83 things:
that an east-facing wall really sits on the east edge of its square, that walls
run floor to ceiling, that merged geometry has exactly six vertices per quad,
that props sit in the middle of their square and on the floor, that a door
disappears when opened, and that a picked-up fuse leaves the world.

> **The bug this caught.** Facing the wrong way is the classic 3D mistake, and
> the stub can't catch it. So there's a test that works the camera's direction
> out from its own yaw angle and compares it with the way the game thinks you
> are pointing — at six different angles, and four more for WINK. It passes,
> which means the orientation maths is right rather than just looking right.

> ⚠️ **What I could not check.** I have no graphics card here, so I have
> **not seen it render**. The geometry, the camera, the fallback and the AI are
> all proven; whether it actually *looks* good is something you'll have to tell
> me. Open Hush and see.

### 🕯️ Round 11 — WINK gets properly frightening

Five changes, and none of them are just "make it faster".

**1 · It will not let you watch it move.** Look straight at it from across a
room and it **stops dead** and stares back. Look away — even for a second — and
it is suddenly much closer. While your back is turned it moves up to 45% faster.
This only happens beyond about four and a half squares, so it can never freeze
in your face and look broken; up close it just keeps coming, and staring at it
won't save you.

**2 · It cuts you off.** In a chase it now sometimes paths to where you are
*about to be* rather than where you are, so it comes round a corner to meet you
instead of always trailing behind.

**3 · It talks to you.** Seven quiet lines — *"There you are."*, *"You are still
awake."*, *"Say goodnight."* — spoken in the **same voice as tape six**, so the
first time you hear it in a corridor you already know exactly who is speaking.
Rare, and only when it's within six squares.

**4 · The music box.** A little lullaby starts up when it's hunting you — this
was a toy factory, after all. It plays **faster and further out of tune the
closer it gets**, so you can hear it coming before you see it, and it stops the
moment it loses you. An original eight-note motif, made with oscillators.

**5 · Your torch gives out when it's near.** The light flickers harder the
closer it gets and occasionally drops out altogether, and the dark squeezes in
as your fear rises. The light itself becomes a warning you learn to read.

**All of it is on a dial.** `DREAD` scales every one of these by scare level —
**Mild switches the whole lot off**: no stalking, no whispering, no music box,
no failing torch. Tests confirm each one.

> **Is it still fair?** A test plays 2,500 steps on **Nightmare** with
> everything on, and checks you don't just get caught over and over. And the
> stalk-distance floor is tested from close range, so the freeze can never look
> like a bug.

### 🗣️ Round 10 — the tapes talk

The tapes are now **read aloud**, using the browser's own speech synthesis. No
sound files, so the page still downloads in one piece.

**Six speakers, told apart by how they talk:**

| Tape | Who | How they sound |
|---|---|---|
| 1 | The announcer | bright and salesy — fast, high |
| 2 | The night worker | tired — slower, flat |
| 3 | The supervisor | ashamed — slowest, lowest of the humans |
| 4 | The researcher | clinical, even |
| 5 | The last night | frightened — fastest, pitched up |
| 6 | **WINK** | very slow, very low |

The script is written out properly rather than reading the captions aloud —
"Machine four. Twelve minutes past three." instead of `MACHINE 4 — 03:12`.

**The subtitles follow the voice.** Each line is spoken as its own utterance,
and the caption on screen switches when the voice does, so the words you read
are the words you hear. If there's no voice available the subtitles fall back to
a steady timer, so the tape is still watchable.

**It degrades properly.** Speech synthesis isn't on every device, `getVoices()`
is often empty until it loads, and some people just don't want it. So:

- a **Tape voices: On / Off** setting, remembered between visits
- turning **sound off** silences the voices too
- if the device has no voice at all, nothing throws — the tapes play with
  subtitles, and Settings says so
- closing a tape, or quitting mid-sentence, **cancels the speech** rather than
  leaving a disembodied voice talking over the menu

> ⚡ **A performance fix fell out of this.** Adding the four TV static frames
> pushed the pre-built shading tables to about **36MB**, and the test suite —
> which builds ~50 game instances — ground to a halt. The tables are now built
> **on demand**: only the surfaces you actually look at get shaded. Heap dropped
> from ~36MB to **7MB**, which matters much more on an old iPad than it does on
> a test runner.

### 📼 Round 9 — the tapes actually play

Watching a tape used to show a sheet of paper with the words on it. Now it
plays on a television.

**Six animated scenes, drawn in code** — no video files, so the page still
downloads in one piece:

| Tape | What you watch |
|---|---|
| 1 · Welcome | The company film — WINK waving on a little stage under the logo |
| 2 · The Night Shift | A sewing machine running by itself in the dark, needle going, cloth feeding through |
| 3 · Filling | A hopper pouring into a limp body on a moving conveyor |
| 4 · Playtest | The observation booth. A child in a chair. WINK opposite — and six seconds in, its head turns to face her |
| 5 · The Last Night | The containment cage, door swinging open from the inside, alarm light pulsing |
| 6 · Goodnight | WINK's face, close up, leaning slowly into the lens for fourteen seconds. It blinks |

**On top of it goes the VHS treatment:** the picture takes a moment to lock on
through the snow, a tracking bar rolls slowly up the screen dragging noise with
it, scan lines, red/cyan colour bleed at the edges, and the curve of the glass.
The deck's own overlay shows **▶ PLAY**, a **running timecode** and the tape
label. The words appear as **subtitles, one line at a time**, and there's a flat
**tape hiss** for as long as it runs.

**The sets in the factory are switched on too.** Each television wall texture is
built in four frames with different static, cycled by the renderer, so the
screens flicker as you walk past. A test checks that only the screen area
changes between frames — the cabinet around it must stay put.

Once you've watched everything, the sets **replay the tapes in order**, so you
can go back and watch one again.

> ⚠️ **A second bug, found while testing this one.** `pressQuit()` began with
> `if (!running) return;` — and every overlay pauses the round. So the **Quit
> button silently did nothing** whenever a note, tape or keypad was open. Worse,
> my earlier stuck-state test had "passed" on this: it checked `running` was
> false after quitting, which was already true because the note had paused it.
> The test was passing for the wrong reason. It now checks what quitting is
> actually meant to do — put you back on the menu — and there are six new checks
> that you can quit with each overlay on screen.

### 🧊 Round 8 — the freeze

**You reported the game kept pausing. It was a real bug, and a bad one.**

Watching a tape called `showTape()`, which set `running = false` to stop the
world while you read. Closing the box ran this:

```js
$('noteView').addEventListener('click', () => $('noteView').classList.remove('on'));
```

That hides the box — and does nothing else. `running` stayed `false`, the
animation-frame chain was never restarted, and **the game was frozen for good.**
The picture stayed on screen, so it looked like a pause rather than a crash.

Every overlay now goes through one shared pair, `pauseRound()` and
`resumeRound()`, and closing any of them restarts the loop. Along the way:

- **Reading a note now pauses too.** It didn't before — the monster kept walking
  around while you had a full-screen note in your face, and could catch you
  mid-sentence with no warning.
- **The clock doesn't jump.** `lastT` is reset on resume, so staring at a note
  for thirty seconds doesn't teleport the monster across the map on the next
  frame. There's a test for exactly that.
- **Starting a round always clears a stale pause**, so nothing can carry over.

> ⚠️ **My first attempt at the fix had its own bug.** `resumeRound()` cleared the
> "paused" flag *before* checking whether another overlay was still open — so
> opening the keypad on top of a note and closing the keypad threw the flag
> away, and closing the note then had nothing left to resume from. The tests
> caught it. The checks now all happen before the flag is touched.

**A new suite, `stucktest.js`, exists purely to hunt for this class of bug.** It
opens every overlay and closes it every possible way, opens the same one three
times over, quits from inside one, starts a fresh round mid-overlay, and checks
the source for any place that stops the loop without a documented way back. 28
checks.

### 📺 Round 7 — nothing floats any more, and the tapes have somewhere to play

**The floating was a real bug, and it affected everything.** A wall one square
away fills the screen from `cy - size/2` to `cy + size/2`, so the floor line
sits at `cy + size/2`. Every object was being drawn between `cy + size*0.14` and
`cy + size*0.34` — which put the fuses, notes, tapes and the generator hovering
at about knee height in mid-air. The monster's feet were off too.

Everything now sits on the floor line, with a **contact shadow** underneath so it
reads as resting on something. There's a test that draws each object at three
distances and checks its lowest pixel actually reaches the floor.

**Anything bolted to a building is now part of the wall.** The generator, the
keypad, the levers and the televisions used to be flat billboards that turned to
face you — which is why the generator looked like it was floating. They're now
**solid cells with their own wall textures**, set into a niche with one open
face you stand at. A billboard can float; a wall cannot.

The map was regenerated to place them properly: 11 wall fixtures, each verified
to have a face you can reach at the right stage of the game.

**The objects were redrawn properly:**

| | Before | Now |
|---|---|---|
| Fuse | two grey rectangles | ceramic cartridge, brass end caps, printed rating band, catches the torchlight |
| Note | one pale rectangle | a printed card lying at an angle, curled edge, lines of type, a red stamp |
| Tape | three rectangles | a video cassette — shell, handwritten paper label, window with two reels of tape visible |
| Reacher | a line and a triangle | a claw resting on its coiled cable, two jaws |
| Generator | a floating grey box | a cabinet set into the wall: louvred vents, a gauge with a needle, a red switch, a warning lamp, bolts |
| Keypad | a floating slab | a steel plate in the wall with a lit display and twelve buttons |
| Lever | two rectangles | a slot in a steel plate with the handle standing in it |

### 📼 Televisions

**Six television sets, one on every floor**, each with a video player slung
underneath and static on the screen.

The tape flow changed to match. Picking a tape up now only **puts it in your
bag** — a prompt tells you to find a set. To actually watch it you walk to a
television and put it in. It plays the earliest tape you're carrying that you
haven't seen, so the story still unfolds in order.

That's a deliberate piece of horror design: watching a tape means **standing
still in the dark with the sound up**, which is exactly when WINK finds you.
The ending now counts what you **watched**, not what you picked up.

### 🦾 The Reacher

A maintenance claw on a spring wire, found on the stuffing floor. It reaches
**about four paces** in a straight line and stops at the first solid thing —
it can't reach through walls. It's how you get at things behind wire: the two
**power terminals** that open the electric door, and **three of the six tapes**,
which are locked in cages.

It's genuinely required, not decoration. A test stands the player on **every
walkable square in the building** and confirms that without the Reacher there is
nowhere at all you can touch a terminal from. Point at something out of reach
without it and the game tells you why rather than doing nothing.

### 📼 Six tapes

One on every floor, found in order as you climb. They're the story: what the
factory made, the night shift that found the machines running by themselves, the
order to fill the big unit with *"something that stays awake"*, the playtest that
got the programme cancelled, and the last night.

**The ending changes with how many you found** — all six gets you the whole
story, and there's a test for each ending.

### 🏃 The final chase

Pulling the third lever puts the shutter up **and tells WINK exactly where you
are.** It stops wandering, stops losing you, and moves 1.35× faster. The run to
the loading bay is the last thing you do.

> ⚠️ **A bug the tests caught before you played it.** Notes used to be picked by
> a hash of their position. When the Reacher's instruction card was added to the
> same list, that maths could hand you the same note twice — and **never show
> you the door code at all**, making the game impossible to finish. Notes are
> now handed out in reading order, and a test checks that the two halves of the
> code always appear on floors you reach *before* the door that needs them.

**A full playthrough now runs as a test.** It walks from the front door to the
loading bay doing every puzzle in order — 3 fuses, the generator, the Reacher,
both terminals, the keypad, three levers in the right order, all six tapes, and
out. 21 checks, and it fails if any single stage becomes unreachable.

### 👹 Round 5 — the monster

The old monster walked in a dead straight line at you from the moment the round
started, and it was drawn as six rectangles. Both are fixed.

**It has four moods now:**

| Mood | What it's doing |
|---|---|
| **Wander** | Hasn't noticed you. Slow, aimless, stops to listen. |
| **Alert** | Heard something. Heads for where the noise came from. |
| **Hunt** | Can actually see you. Fast, and it growls when it spots you. |
| **Search** | Got to where you were and you'd gone. Circles nearby, then gives up. |

The important one is **Search**. It doesn't magically know you moved — so
**hiding genuinely works** — and it lingers for nine seconds, so you daren't
come straight back out. A test proves it: while searching, it does *not* close
the distance to you most of the time. It casts about instead.

It also **stops and listens** at random, standing perfectly still with its head
turning. And a **closed door really does stop it** — 75 of the far rooms are
unreachable until you open the way, so it can't walk through a wall at you.

**It's drawn as a jointed figure**, not boxes. Arms and legs swing on a real
walk cycle driven by how far it has actually moved — stand it still and the legs
stop, which the old one never did. It leans in as it charges, its head turns to
follow you, its jaw opens, and its arms reach out during the last few steps.
Your torch lights it: in the middle of the beam you see burlap, seams and
mismatched button eyes; out at the edge it's just a silhouette and two glowing
eyes, which is worse.

**You can hear it coming.** Footsteps are bursts of filtered noise, one per
stride, quieter with distance and **panned left or right** so you can tell which
side it's circling. Close up you hear it breathing. As your fear climbs, a
heartbeat comes in and speeds up. All generated in code — still no sound files.

### 😱 The jumpscare

It used to just appear. Now the face **charges at the screen** over the first
fifth of a second, then juddering and shaking with a white flash on the first
frame. The stinger is a shrieking downward sweep with a noise slam and a
sub-bass drop under it.

There are **three different faces**, picked at random, so it can't be shrugged
off after the first time. The face is sized to your screen so it isn't
stretched, and it fills the whole display.

> **Nothing gory.** Every face is a stitched-up cloth toy — buttons, seams, a
> torn felt grin. No blood, no wounds. **Mild still shows no face at all**, and
> there's a test that fails if a single pixel is ever drawn on that setting.

### ♾️ The endless map

A second mode on the menu: **ENDLESS**. No puzzles and no exit — the building
simply never stops.

The world is cut into **15×15 chunks** that are built the moment you walk near
them, and thrown away behind you. Each chunk is a perfect maze, and every chunk
has a doorway at the **exact middle of all four edges**, so any two neighbours
always join up. That's what stops the endless world doing what the first
hand-drawn map did — sealing you into a dead end.

Because the same seed always produces the same chunk, walking away and coming
back gives you **the same corridors**, not a fresh scramble.

The monster's pathfinding had to change too: you can't search an infinite map,
so it searches a **26-cell bubble** around itself with a step budget. And it
**speeds up the longer you survive** — from normal to 1.6× over about five
minutes, then capped, so it stays hard but never impossible. Your best run time
is saved.

**Tested:** a flood-fill from the start reached **9,000 squares spanning 178×178
cells** without ever being boxed in, and a 2,500-step walk through freshly
generated chunks never once ended up inside a wall.


> ⚠️ **Two bugs the tests caught before you ever played it:**
> 1. `flashPrompt()` was called but never written — so trying the generator
>    without enough fuses **crashed the game**. That's the most likely first
>    thing anyone does.
> 2. The keypad cleared a wrong code on a `setTimeout`. Type fast, or let the
>    timer slip, and the pad jammed with four dead digits. It now clears on the
>    next keypress instead of trusting a timer.

---

## ⚠️ What still needs doing### 🤖 Bots and team modes

**Game mode** and **Computer players** pickers sit on the main menu.

| Mode | Snakes | How it works |
|---|---|---|
| Free for all | you + 0–5 bots | Last snake alive wins |
| 1 v 1 | 2 | Two teams of one |
| 2 v 2 | 4 | Two teams of two |
| 3 v 3 | 6 | Two teams of three |

- **Empty seats fill with bots automatically** in team modes. Play 3v3 on your
  own if you like — you get five bots.
- Humans are dealt out **alternately**, so two friends land on opposite teams
  rather than both on one side.
- **Team colour beats personal colour.** In team games the glow around your
  snake shows 🔴 Red or 🔵 Blue, because which side someone's on matters more
  than which colour they picked.
- **No friendly fire.** Thor's hammer skips teammates and Iron Man's laser
  passes straight through them to hit the enemy behind. You *can* still crash
  into a teammate's body — that's just part of the game.
- A team is out when all its snakes have crashed. If both teams fall on the same
  tick, the higher **team total** wins.
- Bots get **random skins**, so they use abilities too. They obey the same 15
  second cooldown as you — tested.

**Bot difficulty**

| Level | How it plays |
|---|---|
| 🙂 Easy | Wanders, makes a mistake about a third of the time, rarely uses abilities |
| 😐 Medium | Chases the nearest fruit, avoids danger, uses abilities sensibly |
| 😈 Hard | Also runs a flood-fill to check it isn't sealing itself into a pocket, and uses abilities aggressively |

### 📊 How hard are the bots really? (simulated 1v1, 150 rounds)

Modelling "you" as a beginner who misreacts half the time:

| Bot level | You win | Your score | Bot's score |
|---|---|---|---|
| 🙂 Easy | **51%** | 156 | 206 |
| 😐 Medium | **13%** | 190 | 354 |
| 😈 Hard | **8%** | 179 | 371 |

- **Easy is a genuinely fair match** for a beginner — near enough a coin flip.
- **Medium already wins 87% of the time**, and Hard is only a little above that.
  The big jump is easy→medium, not medium→hard.
- The bots aren't cheating to do it. They see exactly what you see and share
  your cooldowns; they're just consistent. The flood-fill is what stops Hard
  bots trapping themselves, which is how most snake bots die.

If Medium feels brutal, raise its `mistake` value (0.12) in `BOT_LEVELS` near
the top of the file — that one number is most of the difficulty.

---

# 🔤 WUZZLE

A Boggle-style word game. Trace words through a 4×4 grid of letters before the
clock runs out.

**Rules** (real Boggle)

- Drag through **touching** letters — sideways, up, down or diagonally
- No square twice in the same word · 3 letters minimum
- **Qu** is one square but counts as two letters
- **Points = letters − 2.** 3 letters = 1, 4 = 2, 5 = 3, 6 = 4, and so on.
  Every extra letter is worth one more point
- **If two players find the same word, nobody scores it.** That's the real rule,
  and it's what makes the game about finding words others won't

**Scoring**

`points = letters − 2`, so 3→1, 4→2, 5→3, 6→4, 7→5, 8→6…

Boggle's real ladder is 1/1/2/3/5/11, which jumps around and is hard to explain.
The linear rule is easier to hold in your head and always rewards a longer word.

Side effect worth knowing: **scores are about 40% higher** than before, because
4-letter words (the most common kind) went from 1 point to 2. That makes texture
packs unlock faster:

| | first pack | all seven |
|---|---|---|
| beginner (~5 pts/round) | round 3 | round 17 |
| decent (~15 pts/round) | round 2 | round 8 |
| strong (~30 pts/round) | round 2 | round 3 |

If a strong player getting everything in three rounds feels too quick, raise the
`unlockAt` numbers in `THEMES` — they're the only thing that would need changing.

**Board sizes** (Solo → Board size, or Settings for the default)

| Size | Squares | Words hiding on it | Feel |
|---|---|---|---|
| 3 × 3 | 9 | ~69 | Quick. Extra vowels in the dice, or a small board starves |
| 4 × 4 | 16 | ~187 | Classic Boggle |
| 5 × 5 | 25 | ~413 | Big Boggle — far more to find |

- Each size uses a **real dice set**: the standard 16 for 4×4, the Big Boggle 25
  for 5×5, and a 9-dice set picked from the 4×4 dice with the vowel share
  raised to 46%.
- **Duds are rejected.** A raw random roll produced a 3×3 board with a *single
  word* in testing. Boards are now re-rolled until they clear a minimum (25 / 70 / 150 words). Solving costs under 5ms, so it's free.
- Online, the **host's size applies to everyone**. Guests are only sent the
  letters and work the size out from how many there are, so the two can never
  disagree.
- Tiles and gaps resize per board, so 5×5 still fits without scrolling.

> ⚠️ **A crash this caused.** `rollPlayableBoard()` rolled a board at the new
> size but solved it against the *old* neighbour map — so choosing 5×5 while the
> game was on 4×4 crashed on Start. Fixed at the root, and `solve()` now works
> the grid out from the board it's handed rather than trusting the current size.

**Modes**

- **Solo** — 1, 1½ or 3 minutes, then it shows you every word you missed and
  what percentage of the board's points you got
- **Online** — up to 8 players on the **identical board**, racing the same
  clock. Live "words found" counts while you play, full scores at the end

**The dictionary**

- Stored **front-coded**: an uppercase letter says how many characters this word
  shares with the previous one, then the rest. 306 KB → 135 KB, and 69 KB
  gzipped over the wire

**🎨 Texture packs** (Settings → Texture pack)

Six looks for the board. Cosmetic only — same words, same scores, same rules.

| Pack | Look |
|---|---|
| 🌊 Ocean | The original deep blue. Default. |
| ☀️ Sunny | Warm daylight — cream tiles on amber, dark brown letters |
| 🍃 Windy | Pale and airy — white/mint tiles, teal letters |
| ⛈️ Stormy | Dark and moody — near-black tiles, glowing violet letters |
| ❄️ Frosty | Icy — white-blue tiles, deep blue letters |
| 🪵 Sturdy | Stone and wood — brown tiles, mossy green selection |

- A pack is just **11 CSS variables**. Adding one means adding a row of colours
  to the `THEMES` list — no new CSS, no new markup.
- Your choice is saved on the device and the board **fades** between packs
  rather than snapping.
- **Every pack is contrast-checked in the tests.** The first attempt looked fine
  on the unselected tiles but five of six packs had barely-readable letters
  *while selected* — which is exactly when you're staring at them mid-drag. The
  test now requires 4.5:1 (the standard for normal text) for both the resting
  and the selected state, and every pack clears it.

**Fitting on one screen**

Nothing in Wuzzle or the hub ever scrolls. Two things make that true:

1. **Everything is sized in `vh`/`clamp()`** — text, padding, the board and the
   word list all shrink on a short screen before anything else happens.
2. **A measured fit-to-screen scale as a safety net.** After layout, the page
   measures its own content and applies a CSS `scale()` if it still doesn't fit.
   It never scales *up* (that would blur things), only down.

`html,body{overflow:hidden}` means a mistake shows up as clipped content rather
than a silent scrollbar — much easier to notice and fix.

> ⚠️ On a **phone held sideways** there's very little height, so the scale can
> get small. If that reads badly, the fix is a two-column landscape layout
> rather than loosening the no-scroll rule.

**Who's playing, and who's winning**

- In the lobby and during the game, everyone sees **the list of players' names**
  — so you know who you're up against.
- **Nobody sees anyone else's score or word count until the round ends.** The
  host doesn't get a peek either. An earlier version broadcast live counts;
  that's now removed and `pushLive()` is a deliberate no-op with a comment
  saying why.

**⚠️ The one that got away — tracing stopped working**

While restyling, the letter squares were renamed from `.tile` to `.tileL` (to
stop them clashing with the home-screen menu tiles). The place that *creates*
them was updated; the place that *hit-tests* them was not. `tileAt()` went on
looking for `.tile`, never matched anything, and **dragging silently did
nothing at all**.

Two things stop it happening again:

- The class name now lives in a single `TILE_CLASS` constant, declared at the
  top of the file, used by both the renderer and the hit-test.
- `dragtest.js` drives the **real pointer handlers** with real coordinates —
  pointerdown, a series of pointermoves across squares, pointerup — and asserts
  the word is accepted. Verified by putting the bug back: the test fails.

The deeper cause was a **gap in the test harness**, not the game. The fake DOM
never connected `.className` to `.classList`, so a class-name mismatch was
invisible to every test. It does now.

**Things worth knowing**

- Boards use the **real 16 Boggle dice**, not random letters. Random letters
  give unplayable consonant soup; these average ~86 findable words per board,
  and the worst of 50 test boards still had 23.
- The **host re-checks every word** a guest claims — that it's real, and that it
  can actually be traced on that board. A guest can send anything.
- During play only *counts* go over the wire, never the words themselves —
  otherwise you could read your opponents' answers off the network.

---

## 🐞 Bug sweep

A pass over both games looking for anything broken. Four real bugs found, all in
Wuzzle — Snake came through clean.

| Bug | What went wrong |
|---|---|
| **Quitting wiped your points** | Wuzzle threw away everything you'd scored when you left mid-round. Snake had always banked it. Now both do. |
| **Stale word counter** | `updateScore()` rebuilt a `<span id="foundCount">` that already existed in the markup — so the page had **two elements with the same id** and the original sat on "0 words" forever. |
| **"New pack!" banner shown twice** | A guest's results screen redraws (once waiting, once when the host's tally lands), and the unlock banner reappeared each time. |
| **Host tallied too early** | The host added up the instant its own clock hit zero. Guests' clocks start when the "start" message lands, so a word sent in the final moment could miss the count. The host now waits 700ms. |

Also clarified confusing wording: the results screen said "+3 to your total"
next to a table showing 2. Those are different numbers on purpose — pack
progress counts **your own words**, the match score applies the duplicate
cancellation — so it now reads "+3 towards texture packs".

**Two new test suites came out of this:**

- `wzonline.js` — boots **two (and three) complete copies of Wuzzle** wired by a
  fake network, and plays a real match: same board for everyone, words traced by
  dragging, duplicates cancelling, cheat attempts rejected, host leaving. This
  path had never been tested end to end.
- `structuretest.js` — checks all three pages for duplicate ids, unbalanced CSS,
  elements the code reaches for that don't exist, broken links, and ids created
  in JavaScript that clash with the markup. That last check is what would have
  caught the `foundCount` bug on day one.

> ⚠️ Both scanners produced **false alarms** first time by reading ids out of
> comments, CSS selectors and template strings. They now strip `<script>`,
> `<style>` and comments before looking. A test that cries wolf is worse than no
> test.

---

# 🔦 HUSH

A first-person horror game. You're locked in a toy factory; something is in
there with you.

**Three puzzles, in order**

1. **The power** — find 3 fuses, start the generator. Opens the first door.
2. **The code** — a 4-digit code split across two notes. Opens the second door.
3. **The shutter** — three levers, and the order matters. A third note has it.

**How it's built**

No 3D library. It's a **raycaster** — for each of 480 screen columns it walks a
ray through the grid until it hits a wall, and draws that column at a height
based on distance. Same technique as the original Wolfenstein. That means:

- **Nothing to download** beyond the page itself
- The maths is **testable** — 720 rays cast from two positions all land on a
  wall, none escape the building, none run forever
- It runs on anything, including an old iPad

**The monster** hunts by **sound**. Walking is heard from ~3.5 cells, running
from ~9, and it sees ~11 cells if nothing's in the way. It finds you with a
breadth-first search over the grid, re-planned about three times a second.
Walk when it's close.

**The map is generated, not hand-drawn.** My first attempt was drawn by hand and
was badly broken — of the things you need, almost nothing was reachable. It's
now built as four zones stacked up the building, each sealed by one door, with a
perfect maze carved inside each zone so everything within is guaranteed
reachable. A test walks the whole building at every stage and checks both that
you *can* reach what you need, and that you *can't* reach the next puzzle early.

**Scares.** Default is "Spooky" — tense chases, a cartoonish patchwork toy, a
sudden loud reveal when it catches you. **No blood, no gore.** Settings has
**Mild** (no jumpscares at all) and **Tense**, plus a sound toggle. Getting
caught keeps your progress: doors you opened stay open.

**Controls** work both ways — WASD + mouse-look on a laptop, on-screen stick and
drag-to-look on a tablet.

> ⚠️ **Two bugs the tests caught before you ever played it:**
> 1. `flashPrompt()` was called but never written — so trying the generator
>    without enough fuses **crashed the game**. That's the most likely first
>    thing anyone does.
> 2. The keypad cleared a wrong code on a `setTimeout`. Type fast, or let the
>    timer slip, and the pad jammed with four dead digits. It now clears on the
>    next keypress instead of trusting a timer.

---

## ⚠️ What still needs doing

**Upload it, then play it with real people.** All **23 test suites — 1,425 checks
— pass**, but no human has actually played any of this yet. Things worth
watching for:

- Does 6 snakes on a 40×40 board feel crowded or fun?
- Do the trails look good, or do they clutter the board and hide the fruit?
- Are the particles smooth on an older iPad, or do they cause stutter?
- Is ⚡ too strong? Is ❄️ annoying to be on the receiving end of?
- Does online play stay smooth with 5 friends, or does it lag?
- Are the fruits easy to tell apart at small sizes on a phone?
- Do the abilities feel fun or frustrating? Especially Thor's hammer, which the
  simulation says is the strongest against good players.
- Does the ability button get in the way on a phone?
- Do the new menu screens feel better, or is it now too many taps to start a
  game? (Home → Play → 1 Player is 3 taps, where it used to be 1.)

**Wuzzle specifically:**

- Is tracing accurate on a phone, or do fingers slip between squares?
- Is 1½ minutes the right default round?
- Does the dictionary reject words kids think are real? That's the most likely
  complaint. The fix is to lower the frequency cutoff from 2.0 and rebuild.
- Are 8 players too many for one board?
- On a phone in landscape, does the fit-to-screen scale get too small to read?

**Hush specifically:**

- Is it actually frightening, or just dark? Atmosphere is the hardest thing to
  judge without playing.
- Is the monster too aggressive, or too easy to lose? `HEAR_RUN`, `SEE` and its
  speed are the three numbers to turn.
- Do the three puzzles read clearly, or do people wander lost?
- Does the raycaster hold 60fps on an older iPad?
- Are Easy bots actually beatable for a real beginner, and is Medium too big a
  jump? The simulation says easy→medium is a cliff.
- In team modes, is it obvious at a glance who's on your side?

Any of those are easy to tune — they're just numbers in the file.

---

## 💡 Round 4 — if you still want more

1. **Sound effects** — crunch on eating, zap for lightning, thud on crashing,
   fanfare for a reward *(you picked this — next up)*
2. **Obstacles and maps** — walls and mazes, pick a map before you play:
   Open, Cross, Maze, Donut *(you picked this — next up)*
3. **High score list** that survives closing the tab
4. **"Add to Home Screen"** so it feels like a real iPhone/iPad app (no App
   Store, no $99 developer account — a small change to the file)
5. **A homepage listing several games**, once there's a second game
6. **Respawn mode** — instead of watching after you crash, come back small and
   play to a time limit. Good if people get bored waiting

---

## 📝 Notes for next time

- Live site: **https://koolkande-lang.github.io/KanDeGamers/**
- Repo: **github.com/koolkande-lang/KanDeGamers**
- One single file, `index.html` — HTML, CSS and JavaScript all together
- Online play uses **PeerJS** from a CDN. Devices talk directly to each other;
  there is no server of ours and nothing to pay for
- The **host** device runs the real game and sends the picture to everyone else.
  Guests only draw what they're told and send their steering back
- Difficulty: Easy 230ms · Medium 160ms · Hard 110ms · Insane 75ms per move
  (bigger number = slower)
- Canvas is always 720×720 internally; the *number of squares* changes with
  player count, and CSS shrinks the display size to fit the screen

**Bugs found by running two real copies of the game against each other**
(`onlinetest.js` boots a host and a guest in isolated VM contexts and wires
their fake PeerJS together — the only way to test the online path properly):

1. **Guests couldn't use abilities.** `requestAbility()` checked the guest's own
   copy of itself and returned early if it looked wrong — silently. Now the
   guest always asks and the host decides.
2. **Bots were different colours on every screen.** The host broadcast the
   roster *before* assigning colours, and bots join with no colour, so guests
   drew them all green while the host drew them properly.
3. **A connection with no lobby seat was told it was "player -1"**, which
   permanently broke that player's controls. Now skipped, and guests ignore a
   nonsense index.

**Three things in the code that look odd but are deliberate:**

- The tail's glide point is **appended** to the body path, not written over the
  last one. Overwriting made the final segment span two squares, which visibly
  cut the corner whenever the tail rounded a bend.
- Steering from guests is routed through `matchConns`, a **frozen** copy of the
  lobby taken when the match starts — not the live lobby. If someone quits
  mid-game, the live list shrinks and everyone below them would slide onto the
  wrong snake.
- The guest shows a brief **⏳** on the ability button after pressing. The real
  answer comes back from the host within ~45ms, but without that placeholder a
  laggy press looks like the button is broken — which is exactly how this bug
  got reported in the first place.
