# rrrtfolio-music

Tracks, artwork and playlists for the Music page on [1luvbruv.github.io](https://1luvbruv.github.io).

The site reads `library.json` at runtime from GitHub Pages:

`https://1luvbruv.github.io/rrrtfolio-music/library.json`

Use `#/manage` on the main site to upload tracks and edit playlists. Do not commit access tokens.

## Layout

- `library.json` — catalog
- `tracks/` — audio files named `<id>-v<n>.<ext>`
- `artwork/` — track, playlist, and default images
- `.nojekyll` — serve files as-is

## `library.json`

```json
{
  "version": 1,
  "defaultArtwork": null,
  "tracks": [],
  "playlists": [],
  "display": { "playlistOrder": [] }
}
```

### Track

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | Stable id. Replacing audio keeps this id so playlists stay intact. |
| `title` | string | |
| `artist` | string, optional | |
| `file` | string | Path such as `tracks/<id>-v<n>.<ext>` |
| `version` | number | Starts at 1. A replacement writes `v<n+1>` and deletes the old file. |
| `versionLabel` | string, optional | Shown on the Music page when present. |
| `artwork` | string, optional | Path under `artwork/`. Falls back to `defaultArtwork`, then a built-in placeholder. |
| `downloadable` | boolean | When true, the Music page shows a DOWNLOAD link. |
| `durationSec` | number, optional | |
| `addedAt` | string | ISO timestamp |
| `updatedAt` | string | ISO timestamp |

Accepted audio: mp3, wav, flac, m4a/aac, ogg. Files over 100 MB are rejected.

### Playlist

| Field | Type | Notes |
| --- | --- | --- |
| `id` | string | Permalink `#/music/<id>` |
| `title` | string | |
| `description` | string, optional | |
| `cover` | string, optional | Path under `artwork/` |
| `trackIds` | string[] | Order of tracks in the playlist |
| `layout` | `list` \| `grid` \| `compact` | Music page layout |
| `visible` | boolean | Hidden playlists stay in the catalog but not on the Music page |

### Display

`display.playlistOrder` is the Music page order of playlist ids.

While there is no visible playlist with tracks, the Music page keeps the previous SoundCloud embeds.
