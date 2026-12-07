# Post-merge `has_results` (fix exists on a fork; to port)

- Before a merge, babs reads results from job branches; `babs merge` deletes those branches.
- After a merge, babs falls back to looking for `sub-*_*.zip`, which finds nothing with zips off, so merged subjects read as not done.
- A fix was written and passed the end-to-end tests in June 2026: record the job's commit SHA as `has_results`, stamped before the branch is deleted, and drop the zip glob.
- It lives on an older branch of the `asmacdo/babs` fork; it is not upstream and not in the zips-off proof of concept, so it has to be ported.
