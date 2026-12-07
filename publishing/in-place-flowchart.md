# In-place `resampling` → `full`: what depends on what

Read top to bottom: each arrow says why the box below is needed.
Box kinds: **GAP** needs building, **EXISTS** built somewhere, **DECIDE** a call to make, **✗** ruled out.
Dashed arrows are alternatives we would rather not take.
Each box links to a short explainer in `in-place/` (the list under the chart has the same links, for renderers that don't make boxes clickable).

```mermaid
flowchart TD
  G["GOAL<br/>full runs on top of resampling:<br/>one dataset, resampling tagged,<br/>git diff shows what full added"]

  G -.->|"the 11-12 route; a per-project step<br/>repeated in every job"| P["Pipeline mode, merge in each job<br/>(clean only if the merge is deterministic)"]

  G -->|"the project itself must<br/>start from resampling's history"| E["GAP: babs init --existing (PennLINC/babs#420)<br/>+ rename clobbered babs files<br/>+ job sparse checkout adds the project's own sub-XX/"]
  G -.->|"no new init option;<br/>two roots, knows babs's store layout"| M["Plain babs init<br/>+ post-init merge script<br/>(mechababs or user)"]
  M -.->|"same needs"| Z
  E -->|"fMRIPrep can't read zips,<br/>and zips duplicate every file"| Z["EXISTS as PoC: zips off<br/>(PennLINC/babs#327)"]

  Z -->|"babs merge deletes job branches,<br/>then has_results looks for zips"| H["EXISTS on an old fork branch, to port:<br/>post-merge has_results fix"]
  Z -->|"each job writes its scratch path,<br/>so the merge conflicts"| D["GAP (fMRIPrep): DatasetLinks.raw<br/>from the raw DOI (con/mechababs#155)"]
  Z -->|"--explicit saves only declared outputs;<br/>with no zip declared, nothing is saved"| X["GAP: drop --explicit<br/>(its own PR)"]

  X -->|"without --explicit, the save also<br/>commits writes into input datasets"| N["DECIDE: NORDIC denoises in its input,<br/>already inside datalad run:<br/>it adds its own cleanup"]
  X -.->|"limit the save's recursion;<br/>not pursued for now"| R["datalad run -R<br/>(datalad/datalad#8007)"]
  X -.->|"hide input writes;<br/>disliked, not ruled out"| I[".gitignore / .git/info/exclude"]

  click G "in-place/goal.md"
  click P "in-place/pipeline-mode.md"
  click E "in-place/init-existing.md"
  click M "in-place/post-init-merge.md"
  click Z "in-place/zips-off.md"
  click H "in-place/has-results.md"
  click D "in-place/datasetlinks.md"
  click X "in-place/drop-explicit.md"
  click N "in-place/nordic.md"
  click R "in-place/recursion-limit.md"
  click I "in-place/gitignore.md"
```

- [Goal](in-place/goal.md)
- [Pipeline mode, merge in each job (alternative, wrong tool)](in-place/pipeline-mode.md)
- [`babs init --existing`](in-place/init-existing.md)
- [Plain `babs init` + post-init merge (alternative)](in-place/post-init-merge.md)
- [Zips off](in-place/zips-off.md)
  - [Post-merge `has_results`](in-place/has-results.md)
  - [`DatasetLinks.raw`](in-place/datasetlinks.md)
  - [Drop `--explicit`](in-place/drop-explicit.md)
    - [NORDIC](in-place/nordic.md)
    - [`datalad run -R`](in-place/recursion-limit.md)
    - [`.gitignore` / `.git/info/exclude`](in-place/gitignore.md)
