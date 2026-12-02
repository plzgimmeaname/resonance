# Resonance

A little website that runs **on your own computer** (or a small server). People connect their Spotify accounts and it shows them:

- **Feed**: new songs and albums from artists they like, plus things they might enjoy
- **Stats**: a Spotify-Wrapped style recap of your last week, month or year (minutes, top artist, songs, genres, when you listen, new artists), plus an all-time view
- **Discover**: new music picked for their taste (savable as a Spotify playlist)
- **Playlists**: tidy your existing playlists by removing duplicates and songs that don't fit, and adding ones that do
- **Blend**: compare taste with a friend's
- **New releases**: a 🔔 in the corner when your top artists put out something new

Several people can use one copy, each with their own private stats and history. There is also an **admin panel** for the person running the site (you), to see usage, manage users and set the API keys. Nothing is uploaded anywhere except to Spotify and the optional services you switch on.

---

## Before you start (one-time stuff)

You need three things:

1. **A Spotify Premium account.** Since February 2026, Spotify only lets Premium subscribers create a developer app, and the app stops working if the subscription lapses. The Premium account must be the one that owns the developer app (Step 1). Other people you add (up to 5) can have free accounts.
2. **Docker Desktop**, a free program that runs the app in a sealed box (no other installs needed).
   - Download it from https://www.docker.com/products/docker-desktop, install it like any other app, and open it so it's running.
   - To check it worked: open a terminal (see below) and type `docker -v`. You should see a version number.
3. **This folder** (`resonance`), which you already have.

### What's a terminal?
It's a window where you type commands.
- **Mac**: press `Cmd + Space`, type `Terminal`, press Enter.
- **Windows**: press the Windows key, type `PowerShell`, press Enter.

---

## Step 1: Get a Spotify "Client ID"

Spotify needs to know your app exists. Creating one is free, but the account you create it with must have Premium. It takes about 2 minutes.

1. Go to https://developer.spotify.com/dashboard and log in with your Spotify account.
2. Click **Create app**.
3. Fill in:
   - **App name**: `Resonance` (anything works)
   - **App description**: `My music app` (anything works)
   - **Redirect URI**: copy and paste this *exactly*, then click **Add**:
     ```
     http://127.0.0.1:3000/auth/spotify/callback
     ```
   - Tick **Web API**, agree to the terms, and click **Save**.
4. Open your new app, then go to **Settings**. Copy the **Client ID** (a long string of letters and numbers).
5. Still in Settings, open **User Management**. Add **your own name and the email you use for Spotify** (even if you own the app). If you skip this, Spotify will block you with a "not registered" error. You can add up to 5 people.

---

### Don't have Premium? Borrow someone's

The Premium requirement applies to whoever *owns* the developer app, not to the people using it. So a friend or family member with Premium can do Step 1 for you and:

1. Add **your** name and Spotify email under **User Management** (they can add up to 5 people).
2. Send you their **Client ID**. It's an app ID, not a password, and it can't be used to get into their account.

Then you use their Client ID in Step 2 and log in with your own Spotify account. Your listening data stays yours. Their account is never involved after setup, but their Premium must stay active or the app stops working for everyone.

## Step 2: Build and start the app

1. Open a terminal and go into this folder. Type this and press Enter (change the path if your folder is somewhere else):
   ```
   cd /Users/n00b/Coding/resonance
   ```
2. Build and start it (the first build takes a couple of minutes):
   ```
   docker compose up -d --build
   ```
3. Find the admin setup code. Run:
   ```
   docker compose logs
   ```
   Look for a line like:
   ```
   admin setup code: 3f9a1c2b
   ```
   You need it in a moment. It's printed every start until the admin account exists.

The app keeps running in the background (and restarts with Docker). It is only reachable from your own computer, not other devices on your network.

| Do this | Command |
|---|---|
| See logs | `docker compose logs -f` |
| Stop it | `docker compose down` |
| Check it is healthy | `docker compose ps` (shows `healthy` after about 15 seconds) |
| Start it again | `docker compose up -d` |
| Update after changing code | `docker compose up -d --build` |

Your history and login are saved in the `data` folder next to this README, so they survive restarts and rebuilds.

---

## Step 3: Create the admin account

1. In your browser, open **http://127.0.0.1:3000/admin**. (Type it exactly like that. **Don't use `localhost`**, because Spotify won't allow it.)
2. Paste the **setup code** from the logs, choose a password (8 or more characters), and click **Continue**.

The setup code is there so a stranger can't claim the admin account before you do. It's only needed this once.

## Step 4: Add your Spotify Client ID

1. Still in the admin panel, click **Settings**.
2. Paste your **Client ID** from Step 1 into the first box.
3. Copy the **Redirect URI** shown just below it into your Spotify app's settings (if you haven't already).
4. Click **Save settings**.

This is also where you can add the optional keys (Last.fm, Ticketmaster, Anthropic) later. They're saved on the server and never shown again.

## Step 5: Sign in with Spotify

Go to **http://127.0.0.1:3000**, click **Connect Spotify**, approve the permissions, and you're in. Anyone else you've added under **User Management** in Spotify can do the same on their own device.

---

## The admin panel

Open **/admin** any time and sign in with your admin password. It has five tabs:

| Tab | What it's for |
|---|---|
| **Overview** | How many users, plays tracked, Spotify calls and failures, sign-ins per day, most-used features, recent errors |
| **Users** | Everyone who signed in. Sync their history, reset their 👍/👎, disconnect them, block them, or delete them and all their data |
| **Usage** | Spotify API health (calls per hour, failures, rate limiting, slowest and busiest endpoints), feature usage, uptime, database size, memory, and the live server log |
| **Settings** | Spotify Client ID, optional API keys, and changing the admin password |
| **Tools** | Clear caches, sync everyone now, reset votes, prune old logs, and download plays (CSV), the usage log (CSV) or a database backup |

The backup file has Spotify tokens, API keys and the admin password stripped out, so it's safe to keep.

**Forgot the admin password?** Run `docker compose down`, open the database file `data/resonance.db` with any SQLite tool and run `delete from kv where k = 'admin';`, then run `docker compose up -d`. It prints a new setup code in `docker compose logs`. (This also removes saved API keys, so enter them again.)

---

## Tips

- **Song previews**: every song has a play button that plays a 30-second clip. Spotify no longer provides clips to new apps, so Resonance looks the song up on Apple's free iTunes catalog when you click. A few songs have no clip and show "No preview".
- **Stats look empty?** Spotify only reveals your last 50 plays, so Resonance keeps its own record *while it's running*. Leave it running while you listen and your history builds up. "Right now" recommendations and "Taste over time" get better after a few days.
- **Refine your playlists**: open the **Playlists** tab and pick one. Resonance flags duplicates (the same track twice, or another version of the same song) and songs that don't match the rest of the playlist's genres, and suggests songs that would fit. Tick what you want gone and press **Apply to playlist**. Exact duplicates are merged into one copy that stays where the first one was, and **Undo** (right after) adds removed songs back at the end. **Save cleaned copy** makes a new playlist and leaves the original alone. "Fits" is judged by genre only, since Spotify no longer shares audio data with new apps. Spotify only lets apps open playlists you own or collaborate on. If you signed in before this tab existed, it asks you to **Allow playlist editing** once (a new Spotify permission).
- **Import your full history**: request your data at https://www.spotify.com/account/privacy/ (pick **Extended streaming history** for everything, or **Account data** for the last year), unzip it when Spotify emails you, then go to **/import** (there's a link on the Stats tab) and pick the `Streaming_History_Audio_*.json` or `StreamingHistory_music_*.json` files. Plays you already have are skipped, so importing twice is safe.
- **New releases**: twice a day Resonance checks your top artists for anything released in the last two weeks and shows it under the 🔔 at the top. It only checks while the app is running.
- **Recommendations feel off?** Use 👍 and 👎. It learns what you like, and 👎 hides that artist.
- **Feed**: scroll through it one card at a time; songs autoplay as they come into view (toggle with the Autoplay button) and move on when the clip ends. Browsers may need one click on the page first.
- **Add to a playlist**: every song has a **＋** button that adds it to one of your existing playlists.
- **Saving or adding to a playlist didn't work?** Open the account menu (your picture, top right), click **Sign out** and connect again so Spotify can ask for playlist permission.
- **Blend with a friend**: copy your code from the Blend tab and send it to them, then paste theirs. It works between people on different copies of the app too.
- **Your data**: **Delete my data** in the account menu (top right) wipes your history, votes and account from the site.
- **Limit**: Spotify development-mode apps allow 5 users. More than that needs Spotify's approval, which they only give to registered businesses.
- **Share your stats**: the **Share card** button on the Stats tab downloads a picture. **Share link** makes a page with a snapshot of your persona, top artists, songs and genres, plus a **Blend with me** button. It doesn't update on its own (make a new link to refresh it, and the old one stops working), and **Turn off** deletes it. Other people can only open it if your copy is reachable from the internet (see "Seeing accounts from other copies" for the tunnel idea).
- **Light or dark**: pick Light, Dark or Automatic (follows your system) in the account menu. It's remembered per browser.
- **Keyboard shortcuts**: number keys switch tabs, `j`/`k` move through the feed, space plays the current card, `/` jumps to the vibe box. Press `?` for the full list.
- **Genres**: Spotify no longer tells apps an artist's genres, so Resonance gets them from MusicBrainz (free, no key, a little slow the first time) or from Last.fm if you add a key. Each artist is looked up once and remembered.
- **Install it like an app**: in Chrome or Edge, click the install icon in the address bar.

---

## If something goes wrong

| What you see | What to do |
|---|---|
| `command not found: docker` | Docker Desktop isn't installed (or reopen the terminal after installing). See "Before you start". |
| `Cannot connect to the Docker daemon` | Open Docker Desktop and wait until it says it's running. |
| `command not found: cd` / `No such file or directory` | The folder path is wrong. Drag the folder into the terminal window to paste its path after `cd `. |
| Home page says the site isn't set up | The admin hasn't added the Client ID yet. See Steps 3 and 4. |
| I lost the admin setup code | Run `docker compose logs`; the code is printed every start until the admin account exists. |
| Spotify says `INVALID_CLIENT: Invalid redirect URI` | The Redirect URI in the Spotify dashboard isn't exactly `http://127.0.0.1:3000/auth/spotify/callback`. |
| Errors (403) from Spotify even though login worked | The account that owns the developer app needs an active **Premium** plan. |
| Spotify says you're not registered / login fails | Add your name and Spotify email under **User Management** (Step 1.5). |
| `port is already allocated` | Something else uses port 3000. Close it, or in `docker-compose.yml` change the port mapping, `PORT` and `BASE_URL` to 3001, then use port 3001 in your browser and in the Redirect URI. |
| A section says "Something went wrong" | Wait 30 seconds and press the refresh button on that page. Spotify sometimes rate limits. |

---

## Seeing accounts from other copies

If friends run their own copy with the **same Client ID**, their accounts can show up in your admin panel (Users tab, "Other copies"). One copy collects, the others report to it:

1. **Your copy** must be reachable over https (for example through a tunnel such as Cloudflare Tunnel). In **Settings**, set a **Shared key** and leave the collector URL empty. Without a shared key the collector stays off (the Client ID alone isn't secret, since it's in every Spotify sign-in link).
2. **Their copies**: in **Settings** (or `.env` as `REPORT_URL` and `REPORT_KEY`), set the collector URL to your copy's `https://` address and the same key.

Reporting sends only a Spotify name and ID, join and last-seen times and a play count, every 15 minutes. Never tokens or listening history. Copies that report show this in a notice on their connect page, and leaving the URL empty turns it off.

## Optional extras (skip these at first)

Add these in the admin panel under **Settings** to switch on more features:

- **Last.fm API key** (recommended, free at https://www.last.fm/api): "fans of X also like Y" recommendations, new releases from artists similar to yours in the feed, better genre picks (songs come from Last.fm's most-played tracks for each genre instead of Spotify's weak genre search), and faster, more accurate genres
- **Ticketmaster API key** (plus city and country): shows concerts from your top artists in the feed (free at https://developer.ticketmaster.com)
- **Anthropic API key**: adds a "Why?" button that explains each recommendation, and a short summary of your taste

(Advanced: any of these, and `SPOTIFY_CLIENT_ID`, can also be set in a `.env` file next to `docker-compose.yml`, then `docker compose up -d`. Values saved in the admin panel win.)

---

## For developers

- `src/server.ts`: web server and user routes; `src/admin.ts`: admin routes; `src/auth.ts`: sessions, admin password
- `src/spotify.ts`: login (PKCE), per-user token refresh, Spotify API calls
- `src/engine.ts`: taste profile, stats, recommendations, feed, blend
- `src/history.ts`: background play-history collector
- `src/db.ts`: SQLite storage (`data/resonance.db`); `src/context.ts`: which user a request belongs to
- `src/extras.ts`: optional Last.fm / Ticketmaster / Claude; `src/genres.ts`: artist genres and songs per genre (Last.fm, MusicBrainz)
- `src/importer.ts`: Spotify privacy-export import; `src/notify.ts`: new-release notifications; `src/share.ts`: public share links (`/s/:token`, page in `public/share.html`)
- `src/limit.ts`: rate limiting (240 API requests a minute per user, 20 for refreshes, Claude and blend)
- `Dockerfile`, `docker-compose.yml`: container setup (listens on `HOST`, default `127.0.0.1`)
- `public/`: the web UI (plain HTML, CSS and JS, no build step)
  - `lib/router.js`: browser routing (`/feed`, `/stats?range=week`, `/admin/users`, …); each route is a page in `app/pages/` or `admin/pages/` made of an `.html` file (markup and `<template>`s) and a `.js` file exporting `mount(root, ctx)`
  - `lib/dom.js`: helpers that clone templates and fill them with text and attributes (no `innerHTML`)
  - `app/main.js`, `admin/main.js`: route tables and sign-in guards; `app/shared.js`, `admin/shared.js`: api calls and pieces several pages use
  - adding a page: drop `name.html` + `name.js` into a pages folder, add it to the list in `main.js` and to the matching `app.get([...])` in `src/server.ts` or `src/admin.ts`

Spotify removed several API features for new apps (recommendations, audio features, artist genres, popularity, previews, batch lookups, new-release search) and caps search at 10 results. Resonance builds recommendations from your genre profile, Last.fm's top tracks per genre and similar artists, and search, filtered against what you already play. Genres come from Last.fm or MusicBrainz (`src/genres.ts`, cached in the database), previews from iTunes. `npm test` runs the tests in `test/` (Node's built-in runner, each file gets its own temporary database and Spotify is stubbed), `npm run typecheck` checks the TypeScript including the tests, and `npm run build` compiles it to `dist/` (this needs Node.js 22.5 or newer; Docker users don't need it). CI runs all three plus `npm audit` and a Docker build. `src/remote.ts`: reporting between copies.

## License

MIT, see [LICENSE](LICENSE).
