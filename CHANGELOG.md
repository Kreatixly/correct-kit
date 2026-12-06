# Changelog

## Unreleased

- `correct` (from Lernsnap): the plan holds at most three decisions for the owner, ordered by
  impact, each with a recommendation and what happens if nobody decides; never one the contract
  already lets an agent make. Everything else goes in an appendix, one line each, no checkbox.
- Policy: a new baseline is allowed when the same patch adds the guard that reads it (from
  LernSnap ADR 0010, amendment 2026-11-13). Before, every added baseline line was refused, so a
  guard that finds real cases today could never land unattended, and every class whose fix lies
  in excluded code went to the owner. New config keys `guard` (test files that may introduce a
  baseline) and `new_baseline_max` (entries, template default 40; 0 or no `guard` keeps the old
  rule). The baseline must sit under a `tests` path and be named by an added guard line.
  Existing baselines still only shrink. Self-test: seven baseline cases. `correct-act` (select:
  such a class counts as `auto`; fix: how to write the baseline) and the `correct` skill
  (proof step) say so.
- ADR template `auto-draft-prs`: baseline rule; the trial also counts how many classes went to
  the owner (removed if that share does not fall clearly below half).
- `correct-act` (Claude): the "red on the past" worktree lives in `.past` inside the repo instead
  of `/tmp/past`, because the agent may not write outside the repo (unattended runs were denied).
  `.past/` goes to `.git/info/exclude`, so it never lands in the patch.
- `correct-act`: the agent checks its own change against the policy before it finishes
  (`git add -N .` + `correct_policy.sh` on `.correct/self.patch`); `allowedTools` cover exactly
  these commands. The gate still repeats the check.
- `correct-act` select: the JSON array is cut out even when the model writes prose before it; the
  prompt says not to use the per-run limit as a reason for "skip" (the workflow demotes extra
  "auto" entries to "owner").
- `correct-weekly` (Claude): the STATUS line is found anywhere near the top, also with a preamble,
  bold or backticks; a closing code fence after it is dropped. The final message is uploaded as
  artifact `correct-report` for diagnosis. At most three owner decisions as a checklist; the
  appendix has no checkboxes.
- `correct-weekly` (Claude and Copilot): fallback issues ("run failed") no longer count as the
  last report, so a failed run does not move the evidence window to today.

## 0.2.0

- Copilot: `correct-policy` enforced every Copilot coding agent PR (branch `copilot/`), so ordinary
  feature PRs failed the required check. It now runs on every PR and enforces the policy only on
  PRs that close a correction issue or carry `correct-auto`.
- Weekly workflows (Claude and Copilot) assigned the report to `github.repository_owner`, which
  fails for organization repositories, and then created no issue at all. Assignee is now the
  optional repo variable `CORRECT_REPORT_ASSIGNEE`. Copilot weekly gets the fallback issue on failure.
- Runner label is a placeholder (`RUNS_ON`) in every workflow template; GitHub Models gets a
  smaller input (24 KB) than the issue.
- `correct` (after pstack by poteto): new mode `/correct log` right after a correction (first /
  repeat / relapse against the rule table); prose rules shrink once a check enforces them;
  ratchet for widespread patterns; exceptions on the line with reason, expiry and approver, never
  added by agents (policy `forbid`); hollow tests; a check must run in the verify commands;
  delivery order by frequency first.
- Copilot: prompt file `log-correction`, instructions point to it; prompt front matter `agent:`.
- Setup: enterprise checklist (allowed actions, policies, runners, data for GitHub Models).
- Copilot team triage: the weekly run turns evidence into class issues (one class = one wrong
  move = one PR, at most 3 new per run) and one agenda issue. GitHub Models returns JSON fields
  only; `correct_issues.py` validates, shortens and renders them from fixed templates, folds in
  local `/correct log` episodes, reopens relapses, keeps rejected classes closed, closes quiet
  ones, and reports drift (rules added to agent instructions without a check). Raw evidence goes
  to the run summary. Tests: `tests/test_correct_issues.py`.
- Proof check: `check_proof.sh` in `correct-policy` requires a proof section (red / green /
  false alarms) in the description of class PRs.
- `/correct log` writes episodes as comments with a marker and leaves the lifecycle to the
  weekly run; rules and checks only through reviewed PRs. ADR template `team-triage.md` (stage 2,
  agent task API, documented, not adopted). README with flow diagrams and who-does-what tables.
- Skill `recall` renamed to `glean` (no clash with pstack's `/recall`, which restores working
  context). Report folder `.claude/glean/`. Existing installs: rename `.claude/skills/recall/`,
  `.claude/recall/` and the contract lines that mention it.

## 0.1.0

- Skills `correct`, `architect`, `recall` (from LernSnap, project-neutral) and `correct-setup`.
- Claude templates: `correct-weekly`, `correct-act`, `claude-code-review`; policy script with config.
- Copilot templates: weekly evidence digest (optional GitHub Models), `correct-policy` check,
  prompt files, instructions, `copilot-setup-steps`.
- ADR, docs and guard templates; LernSnap example; self-test.
