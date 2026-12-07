# RS Visualizer

An audio visualizer and synced-lyrics player for Spotify on Windows. It follows whatever you play in the Spotify desktop app and adds:

- an edge light around your screen in the album's colours that moves with the beat
- bars, ring or waveform visualizer styles
- synced lyrics that rise line by line, with the active line filling word by word
- a glass player bar, a cover-flow of previous and upcoming songs, the queue, search and a big clock

RS Visualizer is its own app. It is not affiliated with Spotify.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/36356ad3-1050-4bda-b584-7c37207cde7b" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/64dc2208-bfe4-4728-b8ac-84c660f35c91" />



## Run it

1. Install [Node.js](https://nodejs.org) (LTS).
2. Double-click `start.bat`, or run `npm install` then `npm start` in this folder.
3. On first launch RS Visualizer asks for a Spotify Client ID. Create one:
   - Open https://developer.spotify.com/dashboard and create an app.
   - Redirect URI: `http://127.0.0.1:8888/callback` (must be `127.0.0.1`, Spotify rejects `localhost`).
   - Tick **Web API**.
   - Under **User Management**, add the name and email of your Spotify account.
   - Paste the Client ID into RS Visualizer and press Connect.
4. Start a song in the Spotify desktop app.

To make an installer: `npm run dist` (output in `dist/`).

## Keys

| Key | Action |
| --- | --- |
| Space | Play / pause |
| Left / Right | Previous / next |
| L | Lyrics view |
| V | Cycle visualizer style (bars, ring, wave, none) |
| E | Edge light on / off |
| F | Fullscreen |
| H | Hide the interface (visuals only) |
| T | Always on top |
| `[` and `]` | Shift lyric timing by 250 ms |
| / | Focus search |

Click a side card or a queue row to skip ahead to that song.

## How it works

- **Now playing and controls:** Spotify Web API, signed in with PKCE (no secret). Tokens are encrypted with Windows' keystore.
- **Visualizer audio:** Spotify no longer offers audio analysis to new apps, so RS Visualizer listens to Windows' own output (WASAPI loopback, through Electron). This hears everything the PC plays, not only Spotify, and does not record or store audio. If capture fails, the visuals fall back to simulated motion. Click anywhere in the window once if capture asks for a gesture.
- **Lyrics:** [LRCLIB](https://lrclib.net), a free community lyrics database. Songs it lacks show "No lyrics found". Use `[` and `]` if a song's timing is slightly off.

## Spotify limits to know about

- Spotify developer apps in Development Mode require the **app owner to have Premium**, allow up to **5 users**, and only expose a reduced set of endpoints (search returns at most 10 results).
- Play, pause, skip, seek and volume need **Premium** and an active Spotify device (just have the desktop app open).
- The queue and cover-flow depend on Spotify's queue endpoint. If it is unavailable for your app, RS Visualizer still works and shows only the current song.






