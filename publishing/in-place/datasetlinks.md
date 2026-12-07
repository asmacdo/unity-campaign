# `DatasetLinks.raw` (gap, in fMRIPrep; con/mechababs#155)

- fMRIPrep writes the job's scratch path (`.../job-<id>-sub-XX/ds/sourcedata/raw`) into `dataset_description.json`.
- With zips off, every job branch then touches that file with a different value, and `babs merge`'s octopus merge stops on it.
- With zips on it never conflicted: each zip has its own copy; the last one silently wins at extraction.
- Agreed direction (2026-11-11 OpenNeuro meeting): fMRIPrep writes the raw dataset's DOI instead. The fMRIPrep issue is still to be filed.
- Fallback if fMRIPrep doesn't: babs rewrites it after the app runs.
