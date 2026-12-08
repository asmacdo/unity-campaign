# `datalad run -R` (alternative, not pursued for now)

- datalad/datalad#8007: limit how deep `datalad run`'s save recurses, so it saves only the top dataset.
- Raised 2026-12-04; the concern is that it adds a provenance hole instead of fixing the workflow that needs it.
- Revisit if "a run acts only on its root dataset" turns out to be a valid case of its own.
