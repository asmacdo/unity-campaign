# Goal: `full` on top of `resampling`

- fMRIPrep `--level resampling` runs first, as its own babs project.
- fMRIPrep `--level full` then runs on the tip of that dataset, so the published dataset is `resampling`'s commits with `full`'s commits on top.
- `resampling`'s last commit is marked by a tag (or a branch), and `git diff <tag> main` shows exactly what `full` added.
- Outputs are what matter; get there with as little against babs's grain as possible.
- Published as one dataset, named without a stage (see `../naming-and-structure.md`).
