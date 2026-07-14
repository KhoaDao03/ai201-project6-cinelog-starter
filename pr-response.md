# PR Response Doc — CineLog Watchlist Feature

## AI Usage
<!-- Fill in at the end — how you used AI tools during this project -->

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in `services/watchlist_service.py` to match the project's `verb_to_noun` naming convention already used by `add_to_collection()`, `remove_from_collection()`, and `get_collection()`. Before editing, I ran a project-wide search (`grep -rn "save_to_watchlist" --include="*.py" --include="*.md" .`) and found three references: the function definition in `services/watchlist_service.py`, the import in `routes/watchlist/watchlist.py`, and the call site in the same file's `add_film()` view. I updated the definition, the import statement, and the call site to use `add_to_watchlist`.
**How I verified:** Re-ran the same project-wide grep for `save_to_watchlist` after editing and got zero matches (confirmed via a non-zero grep exit code), and a separate grep for `add_to_watchlist` confirmed the new name is used consistently in both files. I then ran the full test suite (`pytest tests/ -v`) and all 4 existing tests passed, confirming the rename didn't break anything that was already covered.

## Comment 2 — Deduplication
**What I did:**
**How I verified:**

## Comment 3 — Missing test
**What I did:**
**How I verified:**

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