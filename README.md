# laurence-playground

A couple of small, self-contained web pages. No build step, no dependencies to
install — each is a single HTML file you can open in any modern browser.

## How this site deploys

GitHub Pages serves this repo straight from the **`main` branch, root folder**.
There is no Actions workflow and there must not be one: adding a workflow that
calls `actions/deploy-pages` switches the site to Actions-built mode and every
file on `main` stops being served.

- Merge to `main` and the live site refreshes in about a minute.
- Each app is either a single HTML file at the root or a folder with its own
  `index.html`. A folder gives the nicer URL, so prefer it for new apps.
- App index: https://laseberini.github.io/laurence-playground/apps/

## 📱 Apps — [`apps/`](apps/index.html)

A list of everything here, plus the sites that live in their own repos.

**Live:** https://laseberini.github.io/laurence-playground/apps/

## 📖 Resume Reader — [`index.html`](index.html)

A mobile-friendly PDF reader that **remembers exactly where you left off**, so
opening a book is one tap instead of scrolling to find your place.

**Live:** https://laseberini.github.io/laurence-playground/

### What it does
- **Pick a PDF once** — the file is cached locally (in your browser's
  IndexedDB), so every visit after that **auto-opens straight to your last
  page**. No re-picking, no uploading.
- **Remembers your spot** — page, scroll position, zoom, and view mode are
  saved per book automatically (on every page turn and when you switch apps).
- **Reflow mode (¶)** — extracts the page text and re-flows it as wrapping
  paragraphs, so zooming changes the text size and the text rewraps to your
  screen (no side-scrolling). Best for plain prose; complex layouts
  (multi-column, tables) may read out of order, so the original fixed layout is
  always one tap away.
- **Navigation** — tap the left/right edges or swipe to flip pages, drag the
  slider to jump, arrow keys on desktop.

### Privacy
Your PDF and reading progress **never leave your device** — there's no server,
no upload, and the file is never committed to this repository. Everything lives
in your own browser.

### Good to know
- Caching is per-browser and doesn't sync across devices.
- iOS Safari may clear cached site data after ~7 days of not visiting; adding
  the page to your Home Screen makes this far less likely. If it ever forgets,
  just pick the file once more.

## 🫙 Chore Jar — [`chores/`](chores/index.html)

Track chores and pocket money for up to four children (it asks for their
names the first time it opens). Tap a chore to add its money,
see what each child is owed, mark payouts, and edit the chore list. Data stays
on the phone; use Settings, then Backup, to save a copy.

Every child has a daily chore, and they swap turns each day. Weekends are free unless switched on
in Settings. A missed one
shows a red cross until the next chore done clears it. While a child is saving for a
goal, a daily chore also earns money towards it. Each child also
has an exercise button, with a count of days this week. **Daily Chores** shows whose
turn it is, **Goals** shows the money.

**Live:** https://laseberini.github.io/laurence-playground/chores/

## 🌿 Fizz Lawn — [`fizz-lawn/`](fizz-lawn/index.html)

A notebook app for Fizz's lawn cutting service. Keep a list of clients, log
each cut (paid or not yet), see who owes money, and see who is due for their
next cut. WhatsApp buttons send a ready-made "your lawn is due" or "payment
reminder" message. Data stays on the phone and, once Google Drive is
connected, is backed up to one file in his Drive after every change. Works with no
signal too (a small service worker keeps a copy of the app on the phone).

**Live:** https://laseberini.github.io/laurence-playground/fizz-lawn/

- Google Drive backup needs a Google OAuth client ID (Web application,
  authorised JavaScript origin `https://laseberini.github.io`, Drive API on).
  Put it in `GOOGLE_CLIENT_ID` in the page, or paste it on the Backup tab.

## 🔴 Mastermind — [`mastermind/`](mastermind/index.html)

The classic code-breaking game, built for phones. Break the computer's code, or
set one and watch the computer crack it (Knuth's minimax strategy). Add it to
your Home Screen to play it like an app.

**Live:** https://laseberini.github.io/laurence-playground/mastermind/

## 👑 King’s Quest — [`kings-quest/`](kings-quest/index.html)

*The Crown of Aldermere*, a classic Sierra-style adventure game built for
phones. Tap to walk, read the story aloud with a phone or AI voice. Your game
saves on the phone. Add it to your Home Screen to play full screen.

**Live:** https://laseberini.github.io/laurence-playground/kings-quest/

## ♟ Chess Club — [`chess-club/`](chess-club/index.html)

A teacher's companion for a beginner school chess club (grades 1–7). One tactic
per class: forks, pins, skewers, discovered attacks, removing the defender,
back-rank mate and checkmate patterns.

**Live:** https://laseberini.github.io/laurence-playground/chess-club/

- Each lesson: the idea in kid-friendly words, teaching tips, an example and 3 puzzles
  (easy, medium, hard).
- Each puzzle: a set-up list to tick off while hanging pieces on the demo board,
  the question for the class, a hint, the solution step by step with arrows,
  why it works, and the wrong answers kids often give.
- Try a child's suggestion on the screen to check it.
- Every puzzle was checked with Stockfish so it has one clear answer.

## ♞ Opening Coach — [`opening-coach/`](opening-coach/index.html)

A chess coach that teaches openings: your own as White and Black, and how to
answer what the other player throws at you. 14 openings, 57 lines, each move
explained in plain words. Every line was checked with Stockfish.

**Live:** https://laseberini.github.io/laurence-playground/opening-coach/

- **Learn** — step through a line on the board with an explanation for every move.
- **Practise** — you play your moves from memory; the coach plays the other side and
  picks different replies. Wrong move? It shows the right one and why.
- **Review** — lines come back on a schedule (1, 2, 4, 8, 16 days) until they stick.
  Lines you get wrong come back straight away.
- Progress stays on the phone; Settings has a backup code to copy or restore.

## ♘ Chess Principles — [`scotch-gambit/`](scotch-gambit/index.html)

"What would you play?" 177 positions as White, mostly from the Center Game
and common replies to 1.e4. Nothing to memorise: any good move counts, and it
names the principle behind it. (It started as a Scotch Gambit trainer, so the
folder keeps that name to keep saved links working.)

**Live:** https://laseberini.github.io/laurence-playground/scotch-gambit/

- Rounds of 8. A bad move shows Black's best answer; try again or tap Show me.
- Retry any position or the whole round, retry the ones you missed, or work on
  one principle. Only the first try counts.
- Each of the 10 principles has its own page: a short explanation, an easy and a
  harder set, and its own reset.
- Every legal move in every position was rated with Stockfish and is stored in
  the page. Progress stays on the phone, and the app updates itself.

## 🧩 Picture Sudoku — [`picture-sudoku/`](picture-sudoku/index.html)

Sudoku for kids, with pictures instead of numbers: animals, fruit, vehicles
or sea creatures. Pick a 4×4, 6×6 or 9×9 grid and Easy, Medium or Hard. Tap a
square, then a picture. **With help**, wrong picks turn red, right ones lock
and there's a Hint button; **No help** is real sudoku. Star rating at the end,
the game in progress is saved on the phone, and it updates itself.

**Live:** https://laseberini.github.io/laurence-playground/picture-sudoku/

## ✖️ Times Tables — [`times-tables/`](times-tables/index.html)

Quick-fire times tables for Zac (2 to 12). Pick a table and type the answer to
each random sum on the number pad. Get a sum right within the time limit
(3 seconds to start), 3 times in a row, and it's automatic and drops off the
list; keep going until the table is clear. Clearing a table wins a coin for
it and starts it fresh, so coins pile up under each table. Questions stay
random and the same sum never comes back until 4 others have been asked (near
the end, known sums fill the gaps), so it's real recall, not short-term memory.
Each table shows a progress bar. On the main page you can set the time limit
(2, 2.5, 3 or 4 seconds) and show or hide a timer bar. Pause any time (it also
pauses when you leave the app), and progress and coins are saved on the phone.
It updates itself.

**Live:** https://laseberini.github.io/laurence-playground/times-tables/

## 🌀 fractal-loop — [`fractal-loop.html`](fractal-loop.html)

A small interactive fractal toy.

## 🎫 Loyalty Cards — [`cards/index.html`](cards/index.html)

Your loyalty barcodes, one tap away.

**Live:** https://laseberini.github.io/laurence-playground/cards/

## 🎂 Daniella's Birthday Quiz — [`daniella/`](daniella/index.html)

A 20-question *Lost* quiz (easy → hard, multiple choice, a drawn picture per
question) for Daniella's 27th. Full marks unlocks her birthday voucher, shown
on screen and downloadable as a PDF.

**Live:** https://laseberini.github.io/laurence-playground/daniella/

- A wrong answer turns red and she tries again; the right one turns green and
  moves on. The end screen says how many she got right first time.
- The voucher is stored encrypted in `gift.bin`, with the key made from the
  20 right answers, so the voucher itself isn't sitting in the public repo.

