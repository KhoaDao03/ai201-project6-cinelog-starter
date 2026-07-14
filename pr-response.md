# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to match the project's `verb_to_noun` naming convention already used by `add_to_collection()`, `remove_from_collection()`, and `get_collection()`. Before editing, I ran a project-wide search (`grep -rn "save_to_watchlist" --include="*.py" --include="*.md" .`) and found three references: the function definition in `services/watchlist_service.py`, the import in `routes/watchlist/watchlist.py`, and the call site in the same file's `add_film()` view. I updated the definition, the import statement, and the call site to use `add_to_watchlist`.
**How I verified:** Re-ran the same project-wide grep for `save_to_watchlist` after editing and got zero matches (confirmed via a non-zero grep exit code), and a separate grep for `add_to_watchlist` confirmed the new name is used consistently in both files. I then ran the full test suite (`pytest tests/ -v`) and all 4 existing tests passed, confirming the rename didn't break anything that was already covered.

## Comment 2 — Deduplication
**What I did:** Used `add_to_collection()` in `services/collection_service.py` as the implementation model. It detects duplicates by querying `CollectionEntry.query.filter_by(user_id=user_id, film_id=film_id).first()` after confirming the film exists, and raises `AlreadyInCollectionError` if a matching entry is found, otherwise it creates and commits a new `CollectionEntry`. I applied the identical pattern to `add_to_watchlist()` in `services/watchlist_service.py`: after the existing `FilmNotFoundError` check, it now queries `WatchlistEntry.query.filter_by(user_id=user_id, film_id=film_id).first()`, and if a matching entry exists it raises a new `AlreadyInWatchlistError` (defined at module level, mirroring `AlreadyInCollectionError`) instead of silently creating a duplicate row. When no duplicate is found, it proceeds to create the `WatchlistEntry` exactly as before.
**How I verified:** Ran `pytest tests/ -v` and all 4 existing tests still passed, confirming the added duplicate check doesn't affect the collection feature's behavior. (Comment 3 only calls for a nonexistent-film test for the watchlist service, so a dedicated duplicate-detection test for `add_to_watchlist()` is out of scope here.)

## Comment 3 — Missing test
**What I did:** Created `tests/test_watchlist.py`, modeled directly on `test_add_to_collection_nonexistent_film_raises` in `tests/test_collection.py`. I reused the same `app` fixture (isolated Flask app with an in-memory SQLite DB, tearing down with `db.session.remove()` / `db.drop_all()`) and the same `sample_user` fixture (creates a `User` and returns its id). I imported `add_to_watchlist` from `services.watchlist_service` and `FilmNotFoundError` from `services.collection_service` — mirroring how `routes/watchlist/watchlist.py` imports `FilmNotFoundError` from the collection service rather than re-exporting it from the watchlist service. The new test, `test_add_to_watchlist_nonexistent_film_raises`, follows the same function-call structure (`add_to_watchlist(user_id=sample_user, film_id=fake_film_id)` inside `pytest.raises(FilmNotFoundError)`) and the same docstring/assertion style as its collection counterpart. One deliberate adaptation: the collection test's `fake_film_id` is a UUID string because `main`'s `Film.id` is a UUID column; on this pre-refactor `feature/watchlist` branch `Film.id` is still an integer, so I used a nonexistent integer (`999999`) to match this branch's actual schema. The test stays scoped to nonexistent-film behavior only, per the comment.
**How I verified:** Ran the focused test with `pytest tests/test_watchlist.py -v` (1 passed), then the full suite with `pytest tests/ -v` (5 passed — the 4 pre-existing collection tests plus the new watchlist test).

## Comment 4 — Default visibility
**My position:**
**Reasoning:**
**Tradeoff acknowledged:**

## Comment 5 — Sort order
**My position:**
**Reasoning:**
**Engagement with reviewer's point:**

## Comment 6 — Rebase
**What conflicted:**
**How I resolved it:**
**How I verified no conflict remains:**

## PR Description
<!-- Written at the end — feature overview, design decisions, manual testing steps -->