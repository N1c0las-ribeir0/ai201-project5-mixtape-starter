# Mixtape Codebase Map

## Main Idea of the Repo

`ai201-project5-mixtape-starter` is a Flask + SQLAlchemy backend for a social music app. Users can share songs, search tracks, create collaborative playlists, log listening activity, track listening streaks, and view friend activity feeds. The project is intentionally structured as a bug-hunt exercise: routes are thin, and most behavioral issues are expected in the `services/` layer.

## Architecture

The app follows a layered pattern:

- **`app.py` (application factory)**
  - Creates the Flask app, configures SQLAlchemy, registers blueprints, and initializes tables.
  - Registers route groups under `/songs`, `/playlists`, `/users`, and `/feed`.

- **`models.py` (data model layer)**
  - Defines core entities: `User`, `Song`, `Playlist`, `ListeningEvent`, `Rating`, `Notification`, and `Tag`.
  - Uses association tables for many-to-many relationships:
    - `friendships` (`User <-> User`)
    - `song_tags` (`Song <-> Tag`)
    - `playlist_entries` (`Playlist <-> Song`) with metadata such as `position`, `added_by`, and `added_at`.

- **`routes/` (HTTP boundary layer)**
  - Handles request parsing, required-field checks, and response formatting.
  - Delegates business logic to services and converts `ValueError` into JSON error responses.

- **`services/` (business logic layer)**
  - Encapsulates logic for streak updates, feed generation, search, playlist retrieval, and notification workflows.
  - This is the main location where project bugs are expected.

- **`tests/` (behavior checks)**
  - `test_streaks.py`, `test_search.py`, and `test_playlists.py` validate core service behavior.

- **`seed_data.py`**
  - Populates a local DB with sample users/songs/playlists/events for manual testing.

## Main Endpoints (and what they do)

### Songs

- `GET /songs/search?q=<term>`
  - Calls `search_service.search_songs()`.
  - Returns matching songs (title/artist) with tag data.

- `GET /songs/<song_id>`
  - Calls `search_service.get_song()`.
  - Returns one song detail by ID.

- `POST /songs/<song_id>/rate`
  - Calls `notification_service.rate_song()`.
  - Creates or updates a `Rating` for `(user_id, song_id)`.

- `POST /songs/<song_id>/listen`
  - Calls `streak_service.record_listening_event()`.
  - Creates `ListeningEvent` and updates user streak state.

### Playlists

- `POST /playlists/`
  - Calls `playlist_service.create_playlist()`.
  - Creates playlist metadata (`name`, `created_by`, `is_collaborative`).

- `GET /playlists/<playlist_id>`
  - Calls `playlist_service.get_playlist()`.
  - Returns playlist metadata.

- `GET /playlists/<playlist_id>/songs`
  - Calls `playlist_service.get_playlist_songs()`.
  - Returns songs in playlist order.

- `POST /playlists/<playlist_id>/songs`
  - Calls `notification_service.add_to_playlist()`.
  - Adds song to playlist and may create a notification for the song sharer.

### Users

- `GET /users/<user_id>`
  - Directly loads `User` from DB and returns profile/streak snapshot.

- `GET /users/<user_id>/streak`
  - Calls `streak_service.get_streak()`.

- `GET /users/<user_id>/notifications?unread_only=true|false`
  - Calls `notification_service.get_notifications()`.

- `POST /users/notifications/<notification_id>/read`
  - Calls `notification_service.mark_as_read()`.

### Feed

- `GET /feed/<user_id>/listening-now`
  - Calls `feed_service.get_friends_listening_now()`.
  - Filters to events from the current UTC day (start-of-day cutoff), deduplicated to one latest event per friend.

- `GET /feed/<user_id>/activity`
  - Calls `feed_service.get_activity_feed()`.
  - Returns latest friend events (default limit 20), regardless of recency window.

## Data Flow Example (Concrete)

### Feature: User adds a song to a playlist and the original sharer gets notified

1. Client sends `POST /playlists/<playlist_id>/songs` with `song_id` and `added_by`.
2. `routes/playlists.py` validates inputs and calls `notification_service.add_to_playlist()`.
3. Service verifies referenced `Song`, `User` (adder), and `Playlist` exist.
4. If the song is not already in the playlist, it appends via the relationship and commits.
5. If `added_by` is different from `song.shared_by`, service calls `create_notification()`.
6. `Notification` row is persisted with type `song_added_to_playlist`.
7. Recipient can later fetch it via `GET /users/<user_id>/notifications` and mark read via `POST /users/notifications/<notification_id>/read`.

This trace shows the route layer as orchestration and the service layer as source of state transitions and side effects.

## Patterns I Notice

- **Thin-route pattern:** Routes are mostly adapters (validate input -> call service -> format JSON).
- **Service-centric behavior:** Core decisions (deduping, recency windows, streak transitions, notification creation) live in `services/`.
- **Model serialization pattern:** Most models expose `to_dict()` for stable JSON responses.
- **Relational modeling pattern:** Join tables are used explicitly for social graph, tags, and ordered playlist contents.
- **Bug-hunt layout:** Existing issues in `README.md` map directly to service modules, which makes debugging traceable from endpoint -> route -> service.

## Bug Discovery Added (Streak Logic)

I identified and fixed a streak-related bug in `services/streak_service.py`:

- **Observed issue:** Consecutive-day listens failed to increment when the second day was Sunday.
- **Root cause:** `update_listening_streak()` had a Sunday guard (`today.weekday() != 6`) in the `days_since_last == 1` branch, so valid Saturday -> Sunday progression reset incorrectly.
- **Fix applied:** Removed the Sunday special-case and used pure day-gap logic:
  - `days_since_last == 0` -> no change
  - `days_since_last == 1` -> increment streak
  - otherwise -> reset to 1
- **Endpoint impact:** `GET /users/<user_id>/streak` now reflects correct streak progression after listen events handled by `POST /songs/<song_id>/listen`.

## Bug Discovery Added (Friends Listening Now Cutoff)

I identified and fixed a feed recency bug in `services/feed_service.py`:

- **Observed issue:** `GET /feed/<user_id>/listening-now` kept showing "yesterday night" events as "listening now" until the same hour the next day.
- **Root cause:** The service used a rolling 24-hour window (`datetime.now(timezone.utc) - timedelta(hours=24)`), which does not match the expected "today" behavior.
- **Fix applied:** Replaced the rolling threshold with start-of-day logic:
  - `now = datetime.now(timezone.utc)`
  - `cutoff = now.replace(hour=0, minute=0, second=0, microsecond=0)`
  - filter with `ListeningEvent.listened_at >= cutoff`
- **Behavior impact:** The listening-now feed now reflects "played today" instead of "played in the last 24 hours."

## Bug Discovery Added (Duplicate Search Results)

I identified and fixed a duplicate-results bug in `services/search_service.py`:

- **Observed issue:** Songs with multiple tags could show up more than once in `GET /songs/search?q=<term>` results.
- **Root cause:** `search_songs()` performed an `outerjoin(song_tags, Song.id == song_tags.c.song_id)` that was never used for filtering. Since the join fans out one row per matching tag, songs with 2+ tags produced duplicate `Song` rows at the SQL level.
- **Fix applied:** Removed the unnecessary `outerjoin` (and the now-unused `Tag`/`song_tags` import), leaving the query to filter directly on `Song.title`/`Song.artist`:
  - `db.session.query(Song).filter(db.or_(Song.title.ilike(...), Song.artist.ilike(...))).all()`
- **Behavior impact:** `GET /songs/search` now returns each matching song exactly once, regardless of how many tags it has.
