# Music App – Features

Overview of all features in **music-frontend2.0** and **music-backend**.

---

## Authentication & User

- **Register** – Sign up with avatar upload (stored via Cloudinary).
- **Login / Logout** – Session with JWT (access + refresh tokens, httpOnly cookies).
- **Refresh token** – Get new access token via `/access-token`.
- **Current user** – Get logged-in user profile (`/current-user`).
- **Update profile** – Update user details and avatar.
- **Change password** – Secured with JWT.
- **Delete account** – Remove user (secured).
- **Listen history** – Get user’s listen history.
- **User preferences** – Preferred genre and language (post/get).
- **Channel profile** – Get user channel profile by channel id.

---

## Songs & Playback

- **Song by ID** – Get single song details (from JioSaavn) including lyrics.
- **Trending songs** – List of trending songs (from JioSaavn content).
- **Song suggestions** – “More like this” suggestions for a song (radio-style from JioSaavn).
- **All songs** – List all songs (from DB) for authenticated user.
- **Music player** – Play/pause, seek, progress bar, current time/duration.
- **Queue** – Up next (playlist/album/suggestions), next/previous track.
- **Keyboard shortcuts** – Space: play/pause; **M**: mute/unmute.
- **Volume** – Slider with mute state; volume persisted in Redux.
- **Loop** – Toggle loop for current track.

---

## Playlists

- **Create playlist** – Create new playlist (name, description, public/private).
- **User playlists** – Get all playlists for a user.
- **Playlist by ID** – Get playlist details and songs (JioSaavn or DB).
- **Add song to playlist** – Add a song to a playlist (from “Save to playlist” dialog).
- **Remove song from playlist** – Remove song from playlist.
- **Update / Delete playlist** – Update playlist details or delete playlist.
- **Save to playlist dialog** – Modal to choose playlist or create new one; click-outside to close, black overlay.
- **New playlist dialog** – Create playlist with title, description, visibility (Public/Private).

---

## Artists

- **Artist by ID** – Get artist page (from JioSaavn: songs, albums, details).
- **Artist songs** – Get songs for an artist (JioSaavn).
- **Artist cards** – Navigate to artist page from song/album.
- **Subscribe to artist** – Toggle artist subscription (subscription feature).

---

## Albums

- **Album by ID** – Get album details and songs (from JioSaavn).
- **Multiple albums** – Get several albums by IDs in one request.
- **Album songs** – Get songs for an album (legacy album route).
- **Album page** – Dedicated album view with track list and play.

---

## Search

- **Search all** – Autocomplete-style search (songs, artists, albums combined).
- **Search songs** – Search by song query.
- **Search artists** – Search by artist name.
- **Search albums** – Search by album query.
- **Search index / sendData** – Get DB index data (songs, artists, albums) for search UI.
- **Search page** – Dedicated search results page with tabs/sections for songs, artists, albums.

---

## Likes & Social

- **Like song** – Toggle like on a song (per user).
- **Like comment** – Toggle like on a comment.
- **Comments** – Get all comments for a song; add, update, delete comment (authenticated).

---

## Subscriptions

- **Subscribe to user** – Toggle follow for a user (`/u/:userId`).
- **Subscribe to artist** – Toggle follow for an artist (`/a/:artistId`).

---

## Genre

- **Genre songs** – Get songs/playlist by genre (e.g. mood/activity) from JioSaavn playlists.
- **Genre page** – Browse by genre (e.g. Workout, Sleep, Party).

---

## UI / UX

- **Protected routes** – Main app (home, music, artist, playlist, album, search) requires login.
- **Layout** – Sidebar (menu, playlists) + main content + bottom player bar.
- **Responsive playlist modal** – Save to playlist / New playlist dialogs with overlay and sensible width.
- **Active state** – “Add to playlist” icon highlighted when dialog is open.
- **Skeletons** – Loading skeletons for home, music page, login.
- **Toasts** – Success/error toasts (e.g. “Song added to playlist”, errors).
- **Lyrics** – Lyrics shown on music page (static text from JioSaavn).
- **Up next / queue** – Right panel on music page with next tracks.
- **Artist menu** – On music page, open artist(s) menu and navigate to artist page.

---

## Data Sources

- **JioSaavn (direct API)** – Song details, lyrics, search (songs/artists/albums/all), artist page, album details, playlist details, trending content, song suggestions (radio).
- **Backend DB (MongoDB)** – Users, playlists, likes, comments, subscriptions, and optionally stored songs/artists/albums for search index.

---

## Pages (Frontend Routes)

| Route            | Page        | Description                          |
|------------------|------------|--------------------------------------|
| `/login`         | LoginSignup | Login / Register                     |
| `/`              | Homepage   | Home with trending, cards, lower bar |
| `/music/:id`     | Musicpage  | Song detail, player, lyrics, up next |
| `/artist/:id`    | Artist     | Artist profile and songs             |
| `/playlist/:id`  | Playlist   | Playlist view (JioSaavn or user)      |
| `/album/:id`     | Album      | Album view with tracks               |
| `/search/:querry`| Search     | Search results                       |

All routes under `Layout` (except `/login`) are protected.
