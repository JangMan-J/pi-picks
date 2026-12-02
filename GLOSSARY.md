# pi-picks

Terms for the model picker and persisted favorites.

**Favorites**: The user's ordered list of saved Favorite refs in `settings.json`. A ref stays stored even while its model is unavailable; only explicit removal clears it.
_Not_: Pi's native scoped models (`enabledModels`); Resolved Favorites.

**Favorite ref**: A `provider/id` string identifying one Favorite, compared case-insensitively. Duplicate refs differing only by case collapse to the first stored position on the next successful save (opening the picker never writes).
_Example_: `openai/GPT-4o` and `openai/gpt-4o` are the same ref.
_Not_: a model's display label.

**Resolved Favorites**: The subset of Favorites present in the current catalog, in stored order. Unavailable refs are omitted from the view without being deleted from Favorites.

**Favorites save**: Persisting an explicit change to Favorites. Malformed `settings.json` blocks the save and is left untouched: the picker rolls back to the last saved state, stays open, and reports the error. Unrelated settings are preserved. Concurrent Pi instances are last-writer-wins (no merge).
_Not_: treating malformed JSON as empty; auto-rebuilding; leaving an unsaved Favorite visible.

**Favorites reload**: Reading stored Favorites when the picker opens. An open picker does not watch `settings.json` for external edits; reopening picks them up.

**Favorites clear**: Removing stored Favorite refs in the active scope, including unavailable ones — all Favorites on the Favorites/All tabs, or that provider's Favorites on a provider tab.
_Not_: clearing only Resolved Favorites or only the current search filter.

**Favorites normalization**: On read, a non-array `favorites` value and any empty or non-string entries are ignored (unlike malformed JSON, which fails the save). The next successful save writes the cleaned, deduplicated list.
