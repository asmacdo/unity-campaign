# NORDIC (decide: help it do it right)

- Example: `notebooks/eg_nordic-fmriprep_pipeline.yaml` in babs.
- Pipeline step 1 denoises `inputs/data/BIDS` in place (babs keys this off the container's name containing `nordic`); its `inter_step_cmds` deletes the renamed originals; step 2 (fMRIPrep) reads the result.
- babs generates the whole pipeline script, and the job `datalad run`s all of it, so the denoising is already inside the run; a rerun should redo it (read, not run).
- So the run records are probably reproducible; `--explicit` only keeps the modified input from being saved.
- Proposal: the example adds its own cleanup at the end (e.g. `git -C inputs/data/BIDS reset --hard && git -C inputs/data/BIDS clean -fd` in the last step's `inter_step_cmds`), rather than babs hiding input changes for everyone.
- Asked PennLINC whether the example still matches a recent run.
