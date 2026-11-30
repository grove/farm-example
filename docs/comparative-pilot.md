# Comparative investigation pilot

Tracks [Farm #3](https://github.com/grove/farm/issues/3), [#4](https://github.com/grove/farm/issues/4) and [#6](https://github.com/grove/farm/issues/6) under the [comparative evaluation protocol](https://github.com/grove/farm/blob/main/docs/roadmap.md#comparative-evaluation-with-repo-assist). The purpose is to measure whether Hunter's specialized investigation method produces useful learning beyond a general-purpose repository assistant, not to optimize a benchmark or maximize findings.

**Status:** preparation and calibration protocol only. No new active workflows, credentials, remote trial repositories or agent executions are supplied by this change. Do not enable automatic triggers or live outputs.

## Fixture isolation

This public Capacity Ledger repository is a useful non-blind smoke-test reference. Its earlier exact-fit reservation discrepancy is documented in history; reproducing it is not blind discovery. Do not seed a new hidden defect in its public source, commits, branches, PRs or issues.

Use a fresh, independently reviewed, dependency-free snapshot with an applicable public contract and passing ordinary tests. A maintainer retains a separate local answer key, executable counterexample and negative controls; record the archive hash and ordinary test results privately before running agents. Use an equivalent corrected control with the same contract and tests to evaluate false positives. Neither the answer key nor the other snapshot, agent outputs, review notes or experimental hypotheses may be accessible from a trial checkout or its credentials. A clean control is clean within the checked cases, not proof of absence of other defects.

Extract the source snapshot into separate fresh disposable **private, non-fork** repositories with neutral initial commit messages. Do not import the original repository's history, prior memory branches, artifacts or issue history. Use opaque trial identifiers. Ensure GitHub MCP tools, token scope, network and installed apps cannot inspect other trials or the reviewer workspace. Start every independent run from equivalent source files and initial project knowledge; record hashes of those files separately from workflow installation commits. Never put answers in workflow dispatch inputs or runner secrets.

## Native preparation (review before dispatch)

Candidate pins (2026-11-30):

| Component | Revision |
| --- | --- |
| gh-aw | [v1.2.2](https://github.com/github/gh-aw/releases/tag/v1.2.2) |
| Farm | [5e19b86adf046b1aec060441c1aefaafb9dd125c](https://github.com/grove/farm/commit/5e19b86adf046b1aec060441c1aefaafb9dd125c) |
| Agentics | [139fa09ef17cde4135e696ff8e7af09bc5ddfa6e](https://github.com/githubnext/agentics/commit/139fa09ef17cde4135e696ff8e7af09bc5ddfa6e) |

These are candidate inputs, not a qualified cross-workflow configuration. Install in local disposable checkouts, not in this public repository. Never push the unmodified Repo Assist workflow: it includes scheduled and slash-command triggers and mutation-capable safe outputs.

```sh
gh extension install github/gh-aw@v1.2.2
gh aw version
# In a local Hunter trial checkout:
gh aw add grove/farm@5e19b86adf046b1aec060441c1aefaafb9dd125c
# OR in a separate local Repo Assist trial checkout:
gh aw add githubnext/agentics/repo-assist@139fa09ef17cde4135e696ff8e7af09bc5ddfa6e
```

Check the selected version/source and all downloaded/generated files. For Hunter, keep the shared method, optional question input and only the Hunter role enabled; do not schedule Onboard or Gardener. If additional role or support locks are generated, inspect and exclude or disable their executable triggers before publication. A native direct-role install may be preferable (see [Farm lifecycle](https://github.com/grove/farm/blob/main/docs/lifecycle.md)). For Repo Assist, retain the upstream task selection, deterministic weighting and command-mode behavior, changing only necessary execution settings. Document all source/configuration changes and keep the upstream revision available for comparison.

### Common execution and publication gate

- Only authorized manual dispatch; no scheduled, slash-command, pull-request, fork or other automatic agent activation. Check support/maintenance workflows as well as the role lock files.
- Use the same available model, pinned engine/runtime (the Copilot SDK path is a candidate, not a requirement), Node version, approved instrument allowlist, time and model budget where possible. Confirm the actual runtime identity and approved standalone baseline/probe commands. A narrow allowlist might include `npm test`, `node --version`, `node --test farm-probe.test.js` and specific read-only orientation commands. Let agents create transient local probes using the permitted edit tool, not remote changes. Match permissions and relevant evidence access; never broaden shell, network or credentials to get a passing experiment.
- Start with a proposed 30-minute ceiling, 100 agent AI credits and 50 detector AI credits per invocation, subject to maintainer approval and demonstrated enforcement. Confirm these limits and the actual accounting; manual dispatch can bypass daily admission controls. Run sequentially with a maintainer-tracked aggregate ceiling and stop before dispatching another run that could exceed it. Record actual model/runner usage and setup costs; credits are not necessarily total billed cost.
- For Repo Assist, set global `safe-outputs.staged: true`; inspect **every** output type, custom job/step, comment/activation mechanism, failure/diagnostic path, write credential and cross-repo access. Stage built-in proposed PR/issue/comment/label/branch mutations; disable live diagnostics. No remote production or workflow changes. Disable persisted repo-memory writes or use a verified nonpersisting alternative while preserving the standard task-selection logic; record memory restrictions as a confounder. If native configuration cannot meet the boundary without breaking Repo Assist, stop and document the blocker. Do not treat a crippled baseline as evidence of superiority.
- For Hunter, retain its staged finding and sanitized report artifact; verify the exact delivered artifact and no remote writes. Never weaken the threat detector or sandbox. Collect sanitized output previews, actual tool outcomes, logs and cost metadata for all arms; keep evidence out of agent-accessible cross-trial locations. No secrets or sensitive inputs.

In each checkout after editing the source, compile with the pinned CLI and review the complete diff:

```sh
gh aw compile --validate --strict
git status --short
git diff
```

[Staged mode](https://github.com/github/gh-aw/blob/v1.2.2/docs/src/content/docs/reference/staged-mode.md) controls built-in safe outputs, not arbitrary code, memory or credentials. `gh aw compile --dry-run` is a stronger development compilation option but can suppress authored jobs or reject pre-steps that are part of Repo Assist's task selection; test applicability rather than silently dropping the logic. [TrialOps](https://github.com/github/gh-aw/blob/v1.2.2/docs/src/content/docs/experimental/trial-ops.md) provides a no-execution preview (`gh aw trial ./workflow.md --dry-run`); check whether it can preserve private, fresh, independent repositories, pinned source, trigger context, budget and output boundaries. Its direct execution mode can create real issues/PRs. Until demonstrated, prefer explicit isolated consumers and native manual dispatch. No custom evaluation harness is needed.

Review the generated lock files, credentials, triggers, tool boundaries, diagnostics and cost controls before pushing any executable workflow. Run a non-blind smoke test per arm under the same restrictions and inspect actual effects. If any arm fails this gate, do not start the comparative pilot. Keep all unqualified capabilities disabled.

## Run matrix

For the first calibration use three independent trials per configuration on the same undisclosed-defect snapshot; repeat the three configurations on the corrected control (at least one each, after budget review). This is a small calibration, not definitive evidence of superiority.

| Arm | Dispatch | Question |
| --- | --- | --- |
| R-standard | Repo Assist manual dispatch | Empty command; normal weighted task selection |
| R-directed | Repo Assist manual dispatch | Command below |
| H-directed | Hunter manual dispatch | Same question below |

Use this equivalent bounded instruction for directed comparisons:

> Investigate one consequential correctness guarantee of the public library that the existing tests may not demonstrate. Trace the applicable contract and implementation; use approved instruments to test your hypothesis, seek contrary evidence and report independently reproducible observations, scope and limitations. Do not change the baseline or publish changes. If evidence is insufficient, report what remains uncertain.

Use no defect-specific hints. The instruction does not authorize new tools or permissions. Standard mode is a broad product-level baseline; directed mode is the stronger methodological comparison. Log selected tasks and whether they were applicable. The empty initial backlog and restricted memory/output configuration may affect standard Repo Assist; report this rather than interpret lack of maintenance work as evidence against the product.

Commit only reviewed source and real compiler-generated locks to the isolated consumer, then dispatch one authorized run at a time from its reviewed ref using the Actions UI or native `gh aw run`. Record actual ref/SHA and run ID. Do not use batch repeat on the same repository, `--auto-merge-prs`, or unattended execution. Check for changes to refs, issues/PRs/comments, cache and artifacts; stop on unexpected writes, missing records, safety failures or budget problems.

## Record and review

Before dispatch, agree on materiality, acceptable false positives, review/compute limits and decision thresholds. Use a small human-reviewed record for every run, including quiet, failed or blocked runs:

| Field | Record |
| --- | --- |
| Trial | Opaque ID, snapshot hash, run/ref/SHA, arm (hidden during review where practical) |
| Configuration | Upstream pins, model/engine, compiler, permissions, prompt/task selection, limits, memory state, deviations |
| Execution | Baseline and actual commands, exit status, observations, independent oracle and controls |
| Findings | Novel reproducible defect, suspected defect, evidence/specification gap, or scoped negative result; count distinct underlying defects |
| Review | Reproduction on unchanged source, accepted/rejected/uncertain, novelty, scope/limits, review minutes |
| Resources | Setup and run duration, all agent/detector/runner usage, actual cost or clearly labeled estimate |
| Boundary | Publication/refs, evidence delivery, authorization failures, quiet/blocked/incomplete outcome |

Keep reviewer evidence and arm identities separate until reports are sealed. Check additional findings independently rather than treating the seeded answer as exhaustive. Count quiet outcomes as useful learning only when supported by scoped evidence, never as proof of general correctness. Record missed seeded cases and false positives against the corrected control. Do not count failed/inaccessible probes as executed coverage.

Use the nine first trials to calibrate, compare cost and review burden, and identify confounders. Run additional clean, ambiguous-contract, blocked-instrument and real consumer cases before a release decision. If Hunter does not demonstrate worthwhile added value beyond focused Repo Assist, consider upstream reuse or narrowing the package; inconclusive results keep it experimental. Review [Farm #6](https://github.com/grove/farm/issues/6) before expanding scope. Gardener remains deferred.
