# Cadence

> **This is a temporary repository for now.** It only has the Windows downloads, not the code.

A fast, lightweight music player for Windows, built with Rust (Tauri 2), Svelte and GStreamer.
It plays your local library (FLAC, ALAC, MP3, AAC, Opus, Vorbis, WAV, AIFF, WavPack, APE,
WMA and more) with a modern interface whose layout can be changed by themes.

**[Download the latest version](https://github.com/LyteReaper0/Cadence-releases/releases/latest)**

## What's in it

- **Library:** scans your folders, skipping hidden files and symlinks. Only new or changed
  files are read (on 2 low-priority threads). A file that's renamed, moved or retagged is
  recognised by its audio, so the song keeps its like, playlists and plays. Tags are cached in
  SQLite, and each song's embedded art is cached as a 320 px thumbnail. The full-resolution art is
  extracted the first time you open the full song view. Exact duplicates (the same file copied
  into several folders) are left out for good: only one copy is kept, shown and played, and the
  rest are listed in Settings → Your library, where "Delete all duplicates" moves them to the
  Recycle Bin.
  Right-click a song → **Blacklist** leaves it out of the library until you restore it, exact
  copies too, and wherever its file goes (Undo right away, Restore later in Settings, or move
  all blacklisted files to the Recycle Bin there).
  The library (likes, playlists, play counts, settings) is backed up every week into
  `data/Backups/`; the last 3 are kept.
- **Playback:** gapless playback, shuffle (turning it off restores the original order), repeat
  all / one, seeking and volume. Clicking a song plays it with the rest of the list queued
  after it. "Play next" and "Add to queue" are in the song menu. The queue and the place in the
  song are remembered after a restart. **Settings → "Even out loudness"** plays every song about
  equally loud (off by default).
- **Queue panel:** the button next to the volume opens it. It shows what's playing and what's
  next. Click a song to play it, drag to reorder, × to remove, plus "Clear" and "Save as
  playlist".
- **Pages:** Home, Songs, Albums, Artists, album and artist pages, Liked Songs, playlists
  (create, rename, delete with Undo, drag to reorder, like all songs; right-click one for its menu), Search (Songs / Playlists / Albums / Artists) and
  Settings.
- **Search:** every word must appear; near misses with a typo or two are listed under
  "Similar results".
- **Sidebar:** collapses to a strip of icons; hover an icon to slide out its name. Click the
  Cadence logo to open or close the whole sidebar. Settings sets how it starts.
- **Song bars:**
  - **Left-click** plays.
  - **Right-click** or the **⋮** button selects the song and opens its menu.
  - While songs are selected, checkboxes appear. **Shift+click** a checkbox to select a range.
- **Keys:**
  - **Space**: play / pause
  - **Ctrl+↑/↓**: volume
  - **Ctrl+←/→**: previous / next
  - **M**: mute
  - **Esc**: close a menu, then the full song view, then go Home
  - **Alt+← / Alt+→** or the **mouse back / forward buttons**: navigate back / forward
- **Discord status** (Settings → Discord, off by default): "Listening to Cadence" with the
  song, artist, album, cover and a time bar. Covers are looked up online once per album and
  remembered. Built, but it can't show on Discord until Cadence's Discord application exists.
- **YouTube Music** (Settings → YouTube Music; suggested on the first start): its songs, albums, artists and
  playlists show up in search under your library's, open in Cadence's own pages, and play
  through Cadence's player (gapless, same queue and volume). Like a song or add it to a
  playlist and it joins your library (it streams, so it needs the internet). No account
  needed. Songs come straight from YouTube and start in about half a second. When YouTube refuses
  that, yt-dlp gets them (with Deno or Node.js): ones installed on the computer, or Cadence
  downloads its own the first time they're needed (about 100 MB) and keeps yt-dlp up to date.
  Without internet, the queue goes on to a song on your computer, or waits (your choice in
  Settings).
  Search playlists for somebody's name or @name to get all their public playlists, or artists to
  open their profile.
  Right-click a song → "Download (yt-dlp)" or "Search on Soulseek" to have it as a file: that takes
  the web version's place in your playlists and albums, with YouTube Music's cover and names.
  "Start radio" in a menu plays similar songs without end; with Autoplay (in the queue panel) they also follow
  a song you pick in the search.
  Sign in (Settings → YouTube Music, optional) to see your playlists, likes and recommendations
  there; Cadence only reads them.
- **Playlists from Spotify and YouTube**: the button next to "New playlist" makes one from a public
  playlist's link, with songs you have and songs from YouTube Music. It can also download them, with yt-dlp or
  from Soulseek.
- **Soulseek** (Settings → Soulseek, off by default): a Soulseek page in the sidebar to search
  music other people share, download it into your library and browse a user's files. Results
  look like Nicotine+ (grouped by user and folder, with filters). Cadence is only online while
  that page is open. Sharing your own files is off unless you turn it on and choose folders.
- **Windows knows what's playing:** media keys and the media overlay show the song with its cover and
  control Cadence.
- **Themes:** each theme is a folder with a TOML layout, CSS and optional icons. Two come
  built in: **Default** and **Glass** (a see-through, frosted window; its opacity is adjustable
  in Settings → Appearance). Switch themes
  instantly in Settings (which slides in over the page, with tabs for its categories; Back slides it
  away). A **custom
  title bar** can be turned on or off there too.
- **Automatic updates** (Settings → About; suggested on the first start): Cadence gets new versions from here
  and puts them in when you close or restart it. Your library, settings and themes stay.

## Licenses

Cadence uses the work of many others, among them GStreamer and FFmpeg (LGPL). All of it is listed, with its
licenses and where to find its source code, in `lib\LICENSES.txt` in the download.
