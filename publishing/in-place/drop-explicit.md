# Drop `--explicit` (gap; its own PR)

- babs's job runs `datalad run --explicit` and declares only the zip as output; anything undeclared is silently not saved.
- With zips off there is no zip to declare, so the job would save nothing.
- A plain `datalad run` saves everything the job changed, recursively, including changes inside input datasets.
- That is why babs pushed back when this was first proposed: the NORDIC workflow changes its input dataset.
- Plan: a PR that drops `--explicit`; workflows that change inputs decide explicitly what not to commit; babs cleans up only its own unzip extraction.
