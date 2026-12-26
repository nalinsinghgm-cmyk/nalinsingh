# Gambit Club — functionality audit

Legend: FE = frontend interaction, BE = backend/API, DB = persisted, ERR = error handling.
"Tested" = exercised against the running production build (HTTP calls and/or a headless Chromium session driving two signed-in users).

| Feature | What it does | FE | BE | DB | ERR | Tested |
|---|---|---|---|---|---|---|
| Chess.com game fetch | Username → latest public games via Chess.com API proxy; filters (time class, result, opponent) | ✔ | ✔ | – | unknown user, rate-limit, offline | ✔ |
| Game Review | Stockfish 19 (WASM, in browser) analyses every position, move classification, accuracy, eval graph, key moments, best-move arrows, move list, keyboard nav | ✔ | – | cache in localStorage | engine start failure, invalid PGN | ✔ |
| Paste PGN review | Validates PGN then reviews | ✔ | – | – | invalid PGN message | ✔ (validation) |
| Export PGN / Copy FEN / Analyze position | Download PGN, copy FEN, open the position in the Lab | ✔ | – | – | – | ✔ |
| Save game | Stores PGN in the user's library (Profile → Saved games; reopen in Lab) | ✔ | ✔ | ✔ | invalid PGN, signed-out prompt | API ✔ |
| Analysis Lab | Playable board, live MultiPV Stockfish lines, click line to play, undo, reset, flip, import PGN/FEN, export | ✔ | – | – | invalid FEN/PGN | ✔ |
| Play Computer | Local game vs Stockfish with 6 strengths, takeback, resign, export, review | ✔ | – | – | engine failure toast | ✔ (page loads) |
| Accounts | Register / sign in / sign out, scrypt hashed passwords, cookie sessions | ✔ | ✔ | ✔ | validation + duplicate names | ✔ |
| Personal Arena ID | Unique CH-XXXXXX per user, permanent | ✔ | ✔ | ✔ (unique index) | – | ✔ |
| Challenge by ID | Lookup → profile → settings → send → waiting → auto-enter game; cancel; expiry (5 min) | ✔ | ✔ | ✔ | unknown ID, self, duplicate, expired, declined | ✔ |
| Notifications | Real-time SSE stream, toast, bell, actions (accept/decline challenge, friend request, rematch, room invites) | ✔ | ✔ | ✔ | stale status shown | ✔ |
| Private rooms | Create, code + link, copy/share, join, ready, host settings, start, invite friend, leave/cancel, expiry | ✔ | ✔ | ✔ | invalid/expired/full/closed room | API ✔, UI create ✔ |
| Quick Play | Real queue; pairs two searching users with the same time control | ✔ | ✔ | ✔ | queue expiry | API ✔ |
| Multiplayer game | Server-validated moves, server clocks, flag-fall, resign, abort, draw offer/accept/decline/cancel, rematch, Elo, PGN, history | ✔ | ✔ | ✔ | wrong turn, illegal move, finished game | ✔ |
| Friends | Request/accept/reject/cancel/remove, online status, challenge a friend, invite to room | ✔ | ✔ | ✔ | duplicates, self | API ✔ |
| Profiles | Public profile, stats, recent games, add friend/challenge, edit avatar + Chess.com name | ✔ | ✔ | ✔ | not found | ✔ |
| Leaderboards | Global / friends / weekly / monthly × bullet/blitz/rapid/classical from real games | ✔ | ✔ | ✔ | empty states, signed-out | API ✔ |
| Settings | Board theme (6), piece set (6), orientation, coordinates, highlights, legal moves, animation, sound, site theme | ✔ | – | localStorage | – | ✔ |

Known limitations (stated honestly)
- "Relief 3D" is a shaded 2D set, not a true 3D renderer.
- Real-time uses Server-Sent Events backed by PostgreSQL polling (no custom WebSocket server needed).
- Opening-book labelling is not included; the opening name is shown when the PGN provides it.
- Stockfish lite (single-thread) is used so no special headers are needed; deeper settings are slower on phones.
