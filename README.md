# Whisker Grid

A cozy cat logic puzzle in the style of Meowdoku and LinkedIn Queens.

**Rules:** one cat in every row, every column and every color area. Cats can't touch, not even corner to corner.

* 100 levels: 5×5 boards up to 10×10, from easy to hard. Every puzzle has exactly one solution and can be solved by logic alone.
* **Relaxed** mode: clashing cats show in red; hints are free and unlimited.
* **3 Hearts** mode: a cat in a wrong square costs a heart, and so does each hint. No hints on your last heart.
* A correct move (✕ or cat) made after thinking for more than 10 seconds earns a 👍.
* Finishing a level celebrates new best times, your fastest solve on that board size, perfect or fewest-hearts runs, and replays.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole game: screens, board, rules, settings |
| `levels.js` | The 100 puzzle levels |
| `manifest.webmanifest` | Lets Chrome install the game as an app |
| `sw.js` | Lets the installed app run with no internet |
| `icon-192.png`, `icon-512.png`, `maskable-512.png` | App icons for the Chromebook launcher |

The `tools` folder holds the level maker and icon maker. The game doesn't need it.

## Install it on a Chromebook as an app

Chrome can only install an app from a web address (https), so put the folder online once. GitHub Pages is free.

1. Unzip `whisker-grid-upload.zip` in the Files app.
2. Sign in at **github.com** (or create a free account).
3. Click **+** (top right) → **New repository**. Name it `whisker-grid`, choose **Public**, click **Create repository**.
4. Click **uploading an existing file** (in a repository that already has files: **Add file → Upload files**). Click **choose your files**, open the unzipped folder, press **Ctrl + A** to select all the files, and click **Open**. Click **Commit changes**. Files with the same name as ones already there are replaced.
5. Open the repository's **Settings** → **Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and **/(root)**, then click **Save**.
6. Wait a minute or two. Your game is at `https://YOUR-USERNAME.github.io/whisker-grid/`.
7. Open that address in Chrome on the Chromebook. Click the **Install** icon at the right of the address bar, or the **Install app** button on the game's home screen, or **⋮ → Cast, save, and share → Install page as app**.

Whisker Grid now has its own icon in the Launcher, opens in its own window, and works offline. Progress and best times are saved on the Chromebook.

## Play without installing

Open `index.html` from the Files app. It runs in a Chrome tab, works offline and still saves progress. It just won't have a Launcher icon.

## Updating the game later

1. Replace the changed files in the GitHub repository.
2. In `sw.js`, change `VERSION` (for example `whisker-grid-v2` → `whisker-grid-v3`).
3. The installed app picks up the new version the next time it opens with internet (sometimes the time after).

## Making more levels

New levels only change `levels.js`: upload the new copy to GitHub, bump `VERSION` in `sw.js`, and upload that too. The level screen, locking and progress all grow with however many levels are in the file.
