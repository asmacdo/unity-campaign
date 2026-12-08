# Plain `babs init` + a post-init merge (alternative)

- Run an ordinary `babs init` for `full`, then a script (mechababs, or the user) merges `resampling`'s history in with `git merge --allow-unrelated-histories`, renaming what would clobber (`.babs`, the participant job, ...) in that merge commit, ideally under `datalad run` so it is recorded.
- Tag `resampling`'s side of the merge; `git diff <tag> main` shows what `full` added (plus babs's own scaffold files).
- No new `babs init` option.
- Two root commits (babs's init and `resampling`'s), joined by the merge: less linear than starting from `resampling`.
- The jobs clone from babs's input store, which `babs init` fills; the merged history must be pushed there too, so the script needs to know babs's layout.
- The job's sparse checkout still has to include the project's own `sub-XX/`, which is a babs change either way.
- (Read from babs `main`, not run.)
