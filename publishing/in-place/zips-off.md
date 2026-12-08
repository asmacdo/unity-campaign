# Zips off (PennLINC/babs#327; proof of concept exists)

- With zips on, the dataset root holds `sub-XX_*.zip`; fMRIPrep cannot read those, and `full`'s zip would hold a second copy of every `resampling` file.
- With zips off, the app writes into the dataset root, `--derivatives .` reads `resampling`'s outputs, and unchanged files keep their annex keys (stored once).
- A proof of concept (branch `optional-zip-poc` on the `asmacdo/babs` fork) generates the right scripts for single-app mode; no BIDS App has run with it yet.
- Zip-off jobs have run before on a working branch, SimBIDS only, a few subjects.
- Pulls in three things: post-merge `has_results`, `DatasetLinks`, and dropping `--explicit`.
