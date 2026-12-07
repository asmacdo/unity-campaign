# Pipeline mode (possible, but the wrong tool)

- The 2026-11-12 babs meeting's route: a fresh `full` babs project whose job, in pipeline mode, brings `resampling` in and runs fMRIPrep `--derivatives .` on top.
- Copying `resampling`'s files in gives `full` the files and a pinned link to the `resampling` commit, but no ancestry: nothing to tag, no `git diff` between the stages.
- Ancestry is possible: if each job merges the same `resampling` commit into the same base, every job branch contains it, and `babs merge` carries it into `main`. `datalad run` tolerates the command making its own commits.
- If the merge is built deterministically (fixed identity and dates, renames via `read-tree`/`commit-tree`), every job makes the same merge commit and the octopus merge collapses them to one.
- Why it is still the wrong tool: starting from `resampling` is a once-per-project step repeated in every job; it stays clean only while the merge is byte-identical across jobs (otherwise one redundant merge commit per subject); and every subject's run record carries a merge unrelated to that subject.
- (Read and reasoned from babs `main` @ `211f836`, not run.)
