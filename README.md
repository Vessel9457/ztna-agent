# ztna-agent

Public build mirror for the private Forgejo repo `Delnegend/ztna-agent` -
workflows only, no source. **Edit workflows in Forgejo, not here**: they are
pushed to this repo when a workflow is dispatched.

## Workflows

| Workflow | Trigger | Does |
|---|---|---|
| `ci` | `workflow_dispatch` from Forgejo | Checks the Forgejo source out and runs `just check` |
| `release` | `workflow_dispatch` from Forgejo | Builds `ztna-cli`, `ztna-admincheck`, and `ztna-app` Linux tarballs, publishes a `vX.Y.Z` tag to GitHub Releases (a commit SHA ref is a test build: artifacts stay in the run) |
| `deps` | `workflow_dispatch` from Forgejo | Runs `cargo update` behind the 7-day quarantine and hands the `Cargo.lock` patch back as an artifact |
| `cleanup` | Daily schedule | Deletes old workflow runs (retains 7 days, min 5 runs) |

Assumption: this repo only ever builds `main` (single-branch flow). `ci`'s
concurrency group is `<workflow>-<ref>`, and every dispatch runs on `main`, so
a newer `ci` run cancels one still in progress. If multi-branch builds are
ever added, the group must include the dispatched ref or runs will wrongly
cancel each other.
