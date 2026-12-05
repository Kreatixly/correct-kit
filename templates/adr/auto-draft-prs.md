# {{ADR_TITLE_AUTO}}

<!-- correct-kit template. Adapt to the repo's ADR format and language before committing. -->

**Status:** trial until {{TRIAL_END}}. Extends {{ADR_WEEKLY_REF}}.

**Context:** The weekly report proposes checks (architecture tests, lint rules, doc checks).
Most touch no product behaviour. The owner does not want to handle each one by hand: an agent
should decide whether a class is worth it and present it as a draft pull request.

**Decision:**

- A follow-up workflow (`correct-act`) starts after the report, only when the repository
  variable `CORRECT_ACT_ENABLED` is `true` (kill switch), or by hand.
- **Select** (model, read-only): per class `auto`, `owner` or `skip`, posted on the report
  issue. At most {{MAX_AUTO}} `auto` per run.
- **Implement** (model, read token, toolchain available): `/correct apply` with its proof.
  It does not commit, push or open anything.
- **Limits enforced by the workflow** (`.github/correct/correct_policy.sh` with
  `correct_policy.conf`; gate job with `contents: read`, publish job with write rights but
  without running repository code):
  - only allowed paths ({{ALLOWED_SUMMARY}}); never {{DENIED_SUMMARY}};
  - a check must be added or extended; docs alone are not a fix;
  - no deleted or renamed files; tests never weakened; baselines only shrink, except a new
    baseline created together with the guard that reads it (see below);
  - size limits; patterns of the hard rules rejected outside tests;
  - all verify commands green in the workflow.
- **Always a draft PR**, label `correct-auto`. No auto-merge. **Merging is the approval.**
  Closing without merge means rejected; the next report does not propose the same fix
  without new evidence.
- Workflow files are out of scope (the workflow token cannot push them); such classes go to
  the owner.
- **New baseline with its guard.** A patch may create a new baseline file under the test
  paths when the same patch adds or changes a guard ({{GUARD_SUMMARY}}) that reads it by file
  name. At most {{NEW_BASELINE_MAX}} entries. The guard fails on every finding outside the
  baseline and on every baseline entry that no longer exists. From then on the baseline only
  shrinks; an existing baseline never grows unattended. Enforced by `guard` and
  `new_baseline_max` in `correct_policy.conf`.
  Why: a class whose fix lies in excluded code (feature code, screens) can otherwise only go
  to the owner, because the guard alone is red today. With the baseline the guard lands
  unattended, no new case of the class is added after the merge, and the old cases stay a
  fixed list for the owner.

**Consequences:** A false alarm now costs a PR instead of a line in a report; hence the
selection step, the proof in every PR and the limit per run. At the end of the trial the owner
counts merged, rejected and broken PRs, and **how many classes went to the owner** instead of
an auto PR. The workflow is removed and this decision withdrawn if merged PRs are not a clear
majority, or if the share of owner classes does not fall clearly below half: then the owner
still handles most cases by hand, which is what this decision was meant to stop.
