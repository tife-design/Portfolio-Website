# Coming soon page (boluwatifebabatunde.com)

- `index.html` + `assets/`: the page (intro animation, spinning record, player buttons).
- `api/now-playing.js`: asks Spotify what Tife is playing; falls back to the playlist.
- `api/login.js`, `api/callback.js`: one-time Spotify connection. They switch off once SPOTIFY_REFRESH_TOKEN is set.

Vercel environment variables: SPOTIFY_CLIENT_ID, SPOTIFY_CLIENT_SECRET, SPOTIFY_REFRESH_TOKEN (optional SPOTIFY_PLAYLIST_ID).
Spotify app redirect URI: https://boluwatifebabatunde.com/api/callback
