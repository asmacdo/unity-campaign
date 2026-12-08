# Naming and structure of mechababs output: strawman

How mechababs output is named and laid out, from a preview on hub to its final home under OpenNeuro, so the next campaign (c9: fMRIPrep `resampling` → `full` over the FreeSurfer 8 derivatives) is produced once and never renamed.
Answers con/mechababs#84 (how a produced derivative becomes a published one).

Status words: **decided** (agreed already), **proposed** (this doc, for review), **known** (read in code or observed), **unknown** (untested).
Questions are review comments on the PR, anchored to the line they are about.

## Already decided

- Hub org for all mechababs output: `con-openneuro` on hub.centerforopenneuroscience.org. The final home is OpenNeuro (OpenNeuroDerivatives, OpenNeuroStudies).
- Hub carries all three tiers: derivatives, member studies, and the superstudy.
- The campaign label stays in the published name.
- FreeSurfer 8 is published as its own derivative.
- Annex backend: MD5E (datalad's default, what c8 has) for now; revisit before publishing.

## Naming (proposed)

A derivative's name inside the study and its repo name are separate decisions.
Hub repo names allow only letters, digits, `-`, `_` and `.` (**known**), so no `+`.

The campaign label carries the mechababs marker, so every name that ends in the label says where it came from: e.g. `mb-fs8-c9`.

| place | example (c9 `full` for ds000001) |
|---|---|
| in the study | `derivatives/fMRIPrep-26.0.0+mb-fs8-c9` |
| hub | `con-openneuro/ds000001-fMRIPrep-26.0.0-mb-fs8-c9` |
| OpenNeuroDerivatives | `ds000001-fMRIPrep-26.0.0-mb-fs8-c9` |
| member study on hub | `con-openneuro/study-ds000001-mb-fs8-c9` |
| superstudy on hub | `con-openneuro/OpenNeuroStudies-mb-fs8-c9` |

- No dataset id in the in-study name: the study already says which dataset it is (Yarik, 2026-12-04).
  Today mechababs keeps the id whenever the source sits at `sourcedata/<id>` (c8: `FreeSurfer-8.2.0+ds000001+c8`), so this is a mechababs change, needed before c9.
- Standalone repos: the dataset id is a prefix and the rest matches the in-study name (Yarik, 2026-12-04). Repo names can't hold `+`, so "matches" means with `+` → `-` (fine by Austin).
- No stage in the published name: `full` carries `resampling` (see Multi-stage), so `+full` would mislabel it.

## Structure on hub (proposed)

One repo per object, per campaign, suffixed with the label; nesting mirrors the study tree.
c8 is the worked example (**known**): 63 repos under `asmacdo/*-c8` (31 derivatives with content, 31 member studies and the superstudy as plain git), and a consumer clone from hub installed a member and its derivative by name and fetched content.

## Preview → publish (proposed, run on c8)

- `.gitmodules` URLs name only the final homes (OpenNeuroStudies, OpenNeuroDatasets, OpenNeuroDerivatives).
- The campaign branch commits a datalad `subdataset-source-candidate` in `.datalad/config` that points at hub, so a reviewer's `datalad clone` + `datalad get` resolves to hub without hub entering `.gitmodules`.
- At publication: push derivatives to OpenNeuroDerivatives and content to S3, remove the candidate lines, `git annex drop --from hub` (refuses unless S3 holds the content), PR into OpenNeuroStudies bottom-up, delete the hub repos.
- At abandonment: delete the campaign's hub repos.

## Multi-stage: `resampling` → `full` (proposed)

- `fMRIPrep-26.0.0+resampling+mb-fs8-c9`: an intermediate in the study, not published on its own.
- `fMRIPrep-26.0.0+mb-fs8-c9`: `full`, run on top of `resampling` in the same dataset, the one published; a tag marks where `resampling` ended.
- How babs gets there, what it depends on, and the alternatives: `in-place-flowchart.md` (each box links to a short explainer).

## Out of scope

What files a derivative holds (con/mechababs#88, dropping the template-space BOLDs), publishability checks (defacing con/mechababs#22, BIDS validity con/mechababs#36, license PennLINC/babs#379), getting content off the cluster (con/mechababs#79, remote RIAs), automating the push.
