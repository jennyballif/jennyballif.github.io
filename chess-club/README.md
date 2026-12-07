# Chess Club — Frontend

This is the frontend for the Chess Club app — the files your students and teacher see in their browser.

These are pre-built static files. No installation or build tools required. You just edit one configuration file and upload the files to your web host.

The backend (the server that handles real-time communication) is set up separately. See the [chess-club-backend](https://github.com/sergeballif/chess-club-backend) repo. **Use matching versions of the frontend and backend** — this version needs the current backend.

![Chess Club App](https://raw.githubusercontent.com/sergeballif/chess-club-backend/main/ChessApp.gif)

---

## What it does

- **Poll mode** — students vote on the next move by playing it on their board; the teacher reveals the votes when ready
- **Game mode** — a countdown timer plays the class's most popular move automatically. Optionally the computer plays one side (Easy / Medium / Hard)
- **Team mode** — students are randomly split into a White team and a Black team and vote only on their own team's moves. Each student sees a big team banner, and a team's votes are shown only to that team
- **Observe mode** — students watch while voting is off
- **Teacher tools** — paste a FEN or a PGN, step through moves, draw arrows and color squares for students, a lesson library, copy/download the game as PGN
- **Stockfish analysis** (teacher only) — eval bar and best lines, running in the teacher's browser. It can also score students' votes by how far below optimal each one is, with a leaderboard (lowest average wins)
- **Rooms** — run separate groups with room codes, or just use the main room

---

## What you need

- A place to host static files (GitHub Pages, Netlify, your school's server, etc.)
- Your own backend URL from Render (see the backend repo for instructions)

---

## Step 1 — Download these files

Click the green **Code** button on this GitHub page, then **Download ZIP**. Unzip the folder on your computer.

---

## Step 2 — Edit config.js

Open `config.js` in any text editor (Notepad, TextEdit, VS Code, etc.).

You will see:

```js
window.CHESS_CLUB_CONFIG = {
  socketUrl: 'https://your-backend.onrender.com',
  teacherPasswordEnabled: false,
  ...
};
```

Make the following changes:

- Replace `https://your-backend.onrender.com` with the URL of your own Render backend
- Set `teacherPasswordEnabled: true` if you set a `TEACHER_PASSWORD` on your Render backend (recommended)

Save the file.

---

## Step 3 — Upload to your web host, in a folder named `chess-club`

The app expects to live at an address ending in **`/chess-club/`**, for example `https://yourschool.com/chess-club/`. Put all of these files inside a folder called `chess-club` at the top level of your site. Keep the folder structure intact — do not move files around.

On GitHub Pages, the easiest way is a repository named `chess-club`: its site is `https://yourname.github.io/chess-club/`.

Your app is now live.

---

## How to use the app

- **Students** go to `https://yourschool.com/chess-club/`
- **Teacher** goes to `https://yourschool.com/chess-club/teacher`

If `teacherPasswordEnabled` is `true`, the teacher is asked for the password (it is checked by the server). Students are not prompted for anything; they can type a name so the teacher sees who voted.

**Before class:** the free Render server goes to sleep when unused, and the first visit can take up to a minute to wake it. Open `https://your-backend.onrender.com/health` a minute ahead, or just open the teacher page early — everyone sees a "Connecting…" message until the server is awake.

**Teacher page tips**

- **Room / Mode / Position tabs** — along the top of the right side; click a tab to open or close it
- **Mode** — Poll, Game, Team or Observe. Game and Team mode use the countdown and "reveal at" settings; click *Apply & restart countdown* after changing them. In Poll mode, *Reveal Vote* is at the top of the Votes box
- **Position** — paste a FEN or a PGN and click Load. *Save* stores the position in the lesson library along with the student instructions; use *Prev* / *Next* to move through a lesson. *Export* / *Import* move the library to another computer (it is saved in your browser)
- **Marks** — right-drag on the board to draw an arrow; right-click a square to color it red, or Option+right-click (Alt+right-click on Windows) for green. Students see them; *Clear marks* removes them
- **Engine** — switch it on for an eval bar and the best lines. Students never see it unless you tick *Show best-move arrow* and share your screen
- **Hide eval / Reveal eval** — in the Votes box. While the eval is hidden, the engine's grades stay off the vote bars and students' screens, and the leaderboard waits; *Reveal eval* shows everything at once
- **Scoring** — tick *Score votes with the engine when revealed*. Each revealed vote is scored by how far below optimal it is, in pawns (at most 10 per move); the leaderboard shows each student's average — lowest wins. Scores keep adding up until you click *Reset scores*
- **Rooms** — everyone uses the main room by default. *New room* makes a separate room with a code; share the student link it shows (it looks like `…/chess-club/?room=K7Q2`)

---

## Updating to a new version

When a new version of the frontend is released:

1. Update your backend on Render to the matching version first
2. Download the new ZIP from this repo
3. Edit `config.js` again with your backend URL and password settings
4. Delete the old files on your web host (or at least the old `assets` folder), then upload all the new files — including the `stockfish` folder

---

## Credits

The analysis engine is [Stockfish](https://stockfishchess.org) (via [stockfish.js](https://github.com/nmrugg/stockfish.js)), licensed under the GPL-3.0 — see `stockfish/COPYING.txt`.
