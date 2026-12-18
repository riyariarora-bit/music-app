# Groove

A self-contained, responsive music player built with HTML, CSS, and JavaScript.

## Features

- Play, pause, seek, skip, adjust volume, shuffle, and repeat
- Search tracks by song, artist, or album
- Like tracks and create playlists
- View and play the current queue
- Import audio files from your device
- Save likes, playlist metadata, and collection metadata in browser storage
- Responsive desktop and mobile layouts

## Run

Open `index.html` in a browser, or run a local server from this directory:

```bash
python -m http.server 4173
```

The sample catalog streams demo audio from SoundHelix and needs an internet connection. Audio imported from your device plays in the current browser session; browsers do not let this page restore access to local files after a reload, so select those files again when needed. Likes and playlists are saved in local storage.

