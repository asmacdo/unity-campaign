# `babs init --existing` (gap; PennLINC/babs#420)

- Opt-in: create the babs project from an existing derivative instead of `datalad create`, so the new project starts from its history.
- Rename what the new scaffold would clobber (`.babs`, the participant job, ...) in one recorded commit; then the rest of init as usual (inputs, containers, config, stores).
- The job's sparse checkout must also include the project's own `sub-XX/` (today it checks out only `code`, `containers` and the inputs; inputs already get their `sub-XX/`). Part of the same feature.
- Needs zips off, so the second app can read the first app's files and write beside them.
- The default one-project-per-app workflow is untouched.
