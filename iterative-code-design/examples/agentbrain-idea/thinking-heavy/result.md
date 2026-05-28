# Design: AgentBrain system

## Table of contents

- [Intent / problem statement](#intent-problem-statement)
- [Scope and non-goals](#scope-and-non-goals)
- [Inputs, assumptions, and ChatGPT environment constraints](#inputs-assumptions-and-chatgpt-environment-constraints)
- [Current evidence and inspected files](#current-evidence-and-inspected-files)
- [Validation probes run during design](#validation-probes-run-during-design)
- [Baseline design inventory](#baseline-design-inventory)
- [Iterative design loop evidence](#iterative-design-loop-evidence)
- [Rejected alternatives](#rejected-alternatives)
- [Proposed behavior](#proposed-behavior)
- [System flow diagrams](#system-flow-diagrams)
- [CLI command specification](#cli-command-specification)
- [Architecture and file ownership](#architecture-and-file-ownership)
- [Core API contracts](#core-api-contracts)
- [Configuration design](#configuration-design)
- [Candidate discovery](#candidate-discovery)
- [Classification decision model](#classification-decision-model)
- [Brain repo layout](#brain-repo-layout)
- [Data model details](#data-model-details)
- [Capture transaction design](#capture-transaction-design)
- [Review receipt design](#review-receipt-design)
- [Hook design](#hook-design)
- [Review command/provider interface](#review-commandprovider-interface)
- [Agent-facing messages and reviewer prompt](#agent-facing-messages-and-reviewer-prompt)
- [Search and retrieval design](#search-and-retrieval-design)
- [Proposed design decision ledger](#proposed-design-decision-ledger)
- [Compression review](#compression-review)
- [State, replay, and lifecycle considerations](#state-replay-and-lifecycle-considerations)
- [UI / command / platform considerations](#ui-command-platform-considerations)
- [Privacy and safety guardrails](#privacy-and-safety-guardrails)
- [Edge cases and failure modes](#edge-cases-and-failure-modes)
- [False-green risks](#false-green-risks)
- [Validation plan](#validation-plan)
- [Implementation sequence / patch-shape guidance](#implementation-sequence-patch-shape-guidance)
- [Risk priority for implementation planning](#risk-priority-for-implementation-planning)
- [Open questions / decisions needed](#open-questions-decisions-needed)
- [User-side validation still required](#user-side-validation-still-required)
- [Completion audit against project guides and platform constraints](#completion-audit-against-project-guides-and-platform-constraints)

## Intent / problem statement

AgentBrain is a cross-platform Go CLI that keeps project repositories clean while preserving agent-created scratch artifacts as durable, searchable external memory. The system targets the specific pain point established in the conversation: coding agents freely create non-source files such as Markdown notes, text scratchpads, debug scripts, logs, traces, screenshots, temporary reproductions, and analysis dumps inside a project tree. The user does not want to manage these files manually, add large project-specific ignore rules, or constrain the agent's behavior. The desired result is one external, git-backed "agent brain" for all projects, with project-level metadata, automated capture commits, search, review admission for ambiguous new durable files, and commit-hook enforcement before project commits.

AgentBrain is intentionally not a virtual filesystem and not a source-code governance system. It does not intercept all writes. It does not shadow the whole repo. It does not manage existing committed files. It does not replace Git. It runs as a normal CLI, inspects new candidate files, classifies likely non-durable artifacts, captures them into the brain repo through a loss-safe transaction, removes captured originals only after durability is verified, and blocks commits when ambiguous review items remain.

The short product invariant is:

```txt
Agents may create mess.
Repos stay clean.
The mess becomes durable, searchable memory.
```

## Scope and non-goals

### In scope

- A single cross-platform Go binary named `agentbrain`.
- One central git-backed brain repo for all projects.
- A small project-local config file, `.agentbrain.yml`, focused on classification policy rather than ignore-list maintenance.
- Deterministic classification of new candidate files:
  - files already present in `HEAD` are durable and ignored by AgentBrain;
  - newly staged files are still candidates and are not durable merely because they are staged;
  - hard-capture conventions outrank review zones;
  - review zones admit new durable paths;
  - accepted review items become ordinary durable files after they are committed.
- A Git pre-commit hook that performs automatic cleanup and blocks only when review or deny conditions remain.
- A review receipt system that is admission-based by default, not change-level by default.
- A two-phase capture transaction that never deletes project files before the brain copy and brain commit are verified.
- Search, grep, recent-run, show, and restore commands over the brain repo.
- Configurable review handling: block with an agent-facing message by default; optionally run a configured reviewer command.
- Cross-platform path normalization and hook installation strategy for macOS, Linux, and Windows with Git for Windows.
- Validation plan and implementation sequence for a future Go implementation.

### Non-goals

- No FUSE, OverlayFS, kernel mount, virtual filesystem, write interception, or whole-worktree shadowing.
- No attempt to classify all possible file operations.
- No mutation of project `.gitignore` as the primary mechanism. AgentBrain captures and evacuates files; it does not ask Git to hide them in the project tree.
- No code-quality review for source changes.
- No claim that hooks are a security boundary. Git hooks can be bypassed with normal Git mechanisms, so AgentBrain is a workflow integrity tool, not an access-control system.
- No vendor-specific agent integration in core domain logic. Agent/LLM review is modeled as a provider-neutral command interface.
- No implementation changes in this ChatGPT sandbox. This document is a design artifact only.

## Inputs, assumptions, and ChatGPT environment constraints

### Parsed request

```xml
<design_goal_request>
  <title>AgentBrain system</title>
  <target_design_doc>/mnt/data/design-agentbrain-system.md</target_design_doc>
  <minimum_effort_floor_minutes>15</minimum_effort_floor_minutes>
  <context>Design the hook, config parser, capture transaction, review receipt, any other needed component, and brain repo layout and build a comprehensive code design doc for this system and its components/tools/scripts/etc based on everything discussed. Design it as a clean, cross-platform (macOS/windows/linux) Go application / binary (CLI).</context>
</design_goal_request>
```

### Environment constraints verified here

- No project source repository was verified in `/mnt/data`; the repo probe found no `.git` directory there.
- Git tracked/ignored status for a real user project could not be verified in this sandbox.
- The design is based on the current conversation, the uploaded workflow template, the prior pasted alternative-output context available in the session, and direct sandbox probes.
- Any claim about future Git behavior is a design requirement or implementation guidance, not a verified property of the user's real repositories.

### Assumptions

- AgentBrain will be installed by a developer who can run `agentbrain install-hook` inside each Git project where cleanup enforcement is desired.
- The project has a normal Git worktree for hook enforcement. Non-Git directories may be supported later for manual `scan` and `sweep`, but v1 pre-commit behavior requires Git.
- The brain repo is local-first. Optional remote push is supported but does not block project commits by default.
- `HEAD` is the source of durability: a file path existing in `HEAD` is already project material and is ignored by AgentBrain.
- A newly staged file is not durable. This is the key rule that prevents `git add .` from bypassing capture/review logic.
- Review is admission-oriented by default: approving a new path means the path may become durable in the next commit. It does not mean the exact bytes are frozen unless strict mode is enabled.

## Current evidence and inspected files

| item | evidence | impact on design |
| --- | --- | --- |
| User conversation context | Repeated refinement from ShadowFS to scoped AgentBrain | The design rejects full filesystem shadowing and centers on candidate capture and external brain storage. |
| User configuration direction | `HEAD`/already committed files are durable; review globs remain; conventioned files can bypass review; hook cleans before commit; accepted review items become durable once committed | This becomes the classifier precedence, hook behavior, and review receipt lifecycle. |
| Uploaded workflow template | `/mnt/data/Pasted markdown(3).md` | The document includes baseline inventory, proposed decision ledger, compression review, elapsed-time audit, and validation commands. |
| Prior pasted alternative-output context | `/mnt/data/Pasted markdown.md` | Reinforces what not to do: do not turn the system into a gitignore-shaped keep-list workflow. |
| Sandbox repo probe | `find /mnt/data -maxdepth 3 -name .git -type d` and `git -C /mnt/data status ...` | No real project repo was available; repo-specific Git status and ignore behavior require user-side validation. |
| Elapsed-time probes | `date -u` at workflow start and during work | Used to satisfy and audit the requested minimum effort floor. |


## Validation probes run during design

These probes were run in the ChatGPT sandbox to validate design assumptions that could be checked without the user's real repo.

### Probe 1: staged new files remain detectable

A temporary Git repo was created under `/mnt/data/agentbrain-probe-repo`. After committing `README.md`, the probe created `notes.md`, `auth-debug.ts`, `.ai/docs/new-plan.md`, and `src/new_feature.go`, then staged all files with `git add .`.

Observed command behavior:

```txt
HEAD files:
README.md

Newly staged additions:
.ai/docs/new-plan.md
auth-debug.ts
notes.md
src/new_feature.go

Untracked unignored after git add .:

Status porcelain:
A  .ai/docs/new-plan.md
A  auth-debug.ts
A  notes.md
A  src/new_feature.go
```

Design impact: the hook must inspect newly staged additions, not only untracked files. This validates the D4 requirement that staged additions remain candidates until committed.

### Probe 2: ignored files require a special hard-capture path

The probe repo added `*.log` to `.gitignore`, committed it, then created `debug-output.log`.

Observed command behavior:

```txt
Ignored hard-capture candidate visible to ls-files --others --exclude-standard?

Ignored hard-capture candidate visible with --ignored?
debug-output.log
```

Design impact: if AgentBrain only scans untracked-unignored files, existing ignore rules can leave obvious scratch logs in the project tree. The design therefore includes a constrained hard-capture convention walk rather than a broad ignored-file scanner.

## Baseline design inventory

| id | source | decision | location | current assumption | why it matters now | pressure signal |
| --- | --- | --- | --- | --- | --- | --- |
| B1 | conversation | The original broad design was a virtual/shadow filesystem, but the scope was reduced to artifact capture for known likely junk files. | Conversation design refinement from ShadowFS to AgentBrain | The desired product should avoid FUSE, OverlayFS, and whole-repo write interception. | Keeps the Go application distributable and avoids hard cross-platform filesystem problems. | If users need transparent path-level isolation of all agent writes, this decision would need a separate future product line. |
| B2 | conversation | Project `.gitignore` should not be the mechanism for handling agent junk. | User objection to gitignore-shaped examples | Non-durable files should leave the repo, not remain hidden in it. | Prevents the design from turning into another ignore-list maintenance tool. | If a team explicitly wants untracked junk to remain in working trees, that is a different mode and should not be the default. |
| B3 | conversation | Files already committed in the project are automatically durable. | User clarification of "tracked" as already committed | `HEAD` is the durability boundary, not staging/index membership. | The hook must not treat newly staged files as durable. | If a non-Git backend is added, an equivalent durable baseline must be defined. |
| B4 | conversation | Review is not change-level by default. | User objection to content-hash re-review | Review should admit a new durable path, not approve exact bytes by default. | Avoids repeated review churn and looping between edits and commits. | Sensitive projects may require strict content-hash mode as an opt-in. |
| B5 | conversation | Hard conventions can bypass review even inside review directories. | User example: `-debug.[ext]` files in review globs | Some filenames are always scratch, regardless of directory. | Prevents `.ai/docs/auth-debug.md` from becoming a review burden. | If users overuse broad hard-capture rules, legitimate durable docs can be captured unexpectedly. |
| B6 | conversation | A pre-commit hook should clean automatically and block when review files remain. | User requested hook behavior | Commit is the natural enforcement boundary for repo cleanliness. | The CLI needs a non-interactive hook command with clear agent-facing remediation. | Existing hooks, `core.hooksPath`, or hook bypasses may require integration guidance. |
| B7 | conversation | Accepted review items are staged and committed; after commit they should not be reviewed again. | User requested accepted review lifecycle | Admission receipt must bridge the pre-commit gap until `HEAD` includes the new file. | Requires receipt storage and pruning that avoids stale approval loops. | If a team wants review acceptance to remain unstaged, auto-stage must be configurable. |
| B8 | conversation | One big git-backed brain should store non-source artifacts for all projects. | User's "infinite internal brain" concept | Central storage should be local-first and project-labeled. | Determines brain repo layout, metadata, search, and portability model. | Very large binary artifacts or strict privacy boundaries may require sharding or encrypted remotes. |
| B9 | uploaded file | The requested workflow demands baseline inventory, proposed decision ledger, compression review, validation, and elapsed-time evidence. | `/mnt/data/Pasted markdown(3).md` | The deliverable must be a design document with durable design evidence, not just a prose sketch. | Shapes this document's structure and closeout requirements. | If the design workflow is later converted into an executable project command, evidence capture can be automated. |
| B10 | validation probe | No mounted project repo was verified in the ChatGPT sandbox. | `/mnt/data` repo probe | Real repo Git status and ignore policy cannot be claimed here. | Keeps the design honest and marks user-side validation clearly. | If the user provides an actual repo archive, the design can be reconciled with real files and hooks. |


## Iterative design loop evidence

This section records the durable design questions answered during the design loop. It is intentionally written as design evidence rather than private scratch reasoning.

### Iteration 1: scope compression and product boundary

| question | answer |
| --- | --- |
| How does B1 change the architecture? | B1 rejects whole-filesystem shadowing. The architecture should be a normal CLI plus Git hook plus capture transaction, not a filesystem layer. |
| What is the smallest mechanism that solves the user's pain? | Detect new candidate files, classify likely scratch artifacts, capture them into the brain repo, and remove them only after durable brain commit. |
| What must never become the main UX? | Git-ignore-shaped maintenance. B2 means the tool must evacuate files rather than hide them in the project tree. |
| What is the durability source? | B3 makes project `HEAD` the durable baseline. Existing committed files do not need to be listed in config. |
| What is out of scope for v1? | Full write interception, source-code review, sandboxing, filesystem virtualization, and broad repo policy enforcement. |

### Iteration 2: commit hook and classification correctness

| question | answer |
| --- | --- |
| What bypass would break B3? | Treating staged files as durable would let `git add .` bypass cleanup. Newly staged additions must remain candidates until committed. |
| How should B5 affect precedence? | Hard-capture conventions must outrank review globs, so `docs/auth-debug.md` is captured without review. |
| What should the pre-commit hook fix automatically? | Deterministic captures only: hard-capture and soft-capture candidates that pass deny/security checks and capture transaction verification. |
| What should the hook block on? | Deny matches, unresolved review items, capture errors, recovery-required state, invalid config, and missing brain durability. |
| How can hook behavior avoid divergent logic? | Manual `sweep` and hook cleanup must call the same scanner, classifier, and capture transaction. |

### Iteration 3: review receipt lifecycle

| question | answer |
| --- | --- |
| How does B4 change receipt design? | Review receipts should admit paths by default, not enforce content hashes by default. Strict content mode remains opt-in. |
| How does B7 avoid review loops? | Once a reviewed file is admitted and committed, it exists in `HEAD`; future changes are durable and ignored by AgentBrain. |
| What prevents stale admissions? | Receipts are scoped to current `HEAD`, pruned after commits or head changes, and stored outside the project tree in Git metadata. |
| Should review acceptance stage files? | Yes by default for the user's workflow, but it remains configurable through `review.accepted_auto_stage`. |
| How should agent review integrate? | Through a provider-neutral JSON command interface so core logic is not tied to a specific agent or model. |

### Iteration 4: capture durability and brain layout

| question | answer |
| --- | --- |
| What would cause file loss? | Deleting or moving project files before the brain copy, manifest, commit, and verification complete. |
| How does B8 shape storage? | One central brain repo stores project-labeled runs, manifests, and artifacts for all projects. |
| How should cross-platform artifact paths work? | Store artifacts under safe path-hash plus sanitized basename, with original path recorded in manifest for restore. |
| Where should search indexes live? | Outside the committed brain repo by default, because indexes are rebuildable and machine-specific. |
| How should interrupted transactions replay? | Recovery reads transaction state and manifests, verifies hashes, removes already-captured leftovers, or leaves originals untouched when uncertain. |

### Iteration 5: distribution and validation

| question | answer |
| --- | --- |
| What does B10 prevent this document from claiming? | It prevents claims about real project tracked files, ignored files, hook state, or tests in the user's repos. |
| What must be tested in temp Git repos? | Staged junk capture, review admission, hard-capture precedence, denied secret files, stale receipt pruning, and recovery. |
| What must be tested on all supported OSes? | Hook installation, path normalization, artifact filename sanitization, symlink handling, and Git metadata path resolution. |
| What design choice keeps remote backup from hurting local commits? | Brain remote push is off/manual by default; local brain commit is the default durability point. |
| What remains a real implementation risk? | Existing hook wrapping can surprise projects, so the installer needs dry-run/print-only modes and safe backups. |


## Rejected alternatives

| alternative | why rejected for v1 | when it may become useful |
| --- | --- | --- |
| Full ShadowFS / FUSE / OverlayFS | Solves a broader problem than requested and introduces cross-platform compatibility risks. | A separate sandbox product for all agent writes. |
| Project `.gitignore` mutation | Hides junk but leaves it in the project tree and recreates manual ignore maintenance. | Not recommended as an AgentBrain default. |
| Listing durable files manually | Duplicates Git's committed history and becomes configuration busywork. | Rare override for non-Git directories if supported later. |
| Capturing all Markdown globally | Risks capturing legitimate docs unless every doc zone is configured. | User/team opt-in when they want extremely aggressive cleanup. |
| Content-hash review by default | Creates repeated review churn when agents edit admitted docs. | Strict regulated projects or sensitive release docs. |
| Required remote brain push by default | Network failures would block local project commits. | Teams that require remote durability before source commits. |
| Storing search index inside the committed brain repo | Pollutes the brain repo with machine-specific derived state. | A future portable static index artifact, if intentionally designed. |
| Agent-specific review integration in core | Couples the tool to one model/runtime and hurts portability. | Thin optional adapter packages or examples. |

## Proposed behavior

### Core user flow

```bash
# one-time global setup
agentbrain init

# per project
cd /path/to/project
agentbrain init-project
agentbrain install-hook

# normal usage
# agent works normally and creates files freely
# developer or agent attempts commit
git commit -m "implement feature"

# pre-commit hook runs automatically:
# - captures obvious scratch files into ~/.agentbrain
# - removes them from the project only after durable brain commit
# - blocks if review items or deny items remain
```

### Manual commands

```bash
agentbrain scan             # classify candidate files without changing project or brain
agentbrain sweep            # capture automatic candidates, block/list reviews
agentbrain review           # human admission review for review candidates
agentbrain review --agent   # run configured reviewer command
agentbrain status           # concise summary of project candidates and brain state
agentbrain search "query"   # search brain artifacts and manifests
agentbrain grep "text"      # literal/regex scan of brain repo files
agentbrain recent           # recent captures for current project
agentbrain show <artifact>  # print or open an artifact from brain
agentbrain restore <artifact> [--to path] # restore captured artifact into project or another path
agentbrain doctor           # verify git, config, hook, brain repo, and path handling
agentbrain recover          # reconcile interrupted capture transactions
agentbrain adopt            # clean old pre-existing junk before installing strict hook enforcement
```

### Commit-time behavior

The pre-commit hook invokes:

```bash
agentbrain hook pre-commit
```

The hook is deterministic and idempotent:

1. Resolve project root and load merged config.
2. Compute `HEAD` file set.
3. Collect candidate files from newly staged additions, untracked files, and optionally hard-capture convention walks.
4. Classify candidates using the precedence below.
5. Capture automatic candidates through a two-phase transaction.
6. Remove captured originals from worktree and index only after verified brain commit.
7. Allow accepted review items and optionally stage them.
8. Block the commit if review items remain, deny items exist, capture failed, or recovery is required.
9. Print an agent-facing message explaining the exact next command.

### Classifier precedence

For each normalized project-relative path:

```txt
0. If path exists in HEAD:
   durable; ignore AgentBrain rules.

1. If path is outside repo, under .git, under brain state, or unsafe:
   deny/block.

2. If candidate matches deny rules:
   block; do not capture to brain.

3. If candidate matches hard_capture rules:
   capture; never review.

4. If candidate matches review rules:
   require admission receipt; if accepted, allow/stage.

5. If candidate matches soft_capture rules:
   capture.

6. Otherwise:
   ignore; normal Git decides whether it is committed.
```

Hard capture outranks review. This directly handles conventioned scratch files inside documentation directories.

### Example

Given this `.agentbrain.yml`:

```yaml
version: 1

hard_capture:
  globs:
    - "**/*-debug.*"
    - "**/debug-*.*"
    - "**/*.log"
    - "**/*.trace"
    - "**/agent-notes*"
    - "**/scratch/**"

review:
  globs:
    - ".ai/docs/**/*.md"
    - "docs/**/*.md"

soft_capture:
  globs:
    - "**/*.txt"
    - "**/notes.md"
    - "**/*.tmp"
    - "**/*.bak"

deny:
  globs:
    - ".env"
    - ".env.*"
    - "**/*secret*"
    - "**/*token*"
    - "**/*.pem"
    - "**/*.key"

hook:
  on_review_remaining: block
  review_message: "Run `agentbrain review --agent`, or ask the user which review files should become durable."
```

Classifications:

| path | state | result |
| --- | --- | --- |
| `README.md` | exists in `HEAD` | durable; ignored by AgentBrain |
| `src/new_feature.go` | new source file | ignored by AgentBrain; normal Git can commit it |
| `notes.md` | new | soft capture |
| `auth-debug.ts` | new | hard capture |
| `.ai/docs/auth-debug.md` | new | hard capture, even though it also matches review |
| `.ai/docs/new-plan.md` | new | review admission required |
| `.env.local` | new | deny/block; not captured |


## System flow diagrams

### Normal commit flow

```txt
agent creates files normally
        |
        v
git commit starts
        |
        v
pre-commit hook -> agentbrain hook pre-commit
        |
        v
scan candidates:
  - files in HEAD                => durable ignore
  - staged additions             => candidates
  - untracked files              => candidates
  - hard-capture convention walk => candidates
        |
        v
classify candidates:
  deny -> block
  hard_capture -> capture
  review -> receipt check
  soft_capture -> capture
  ignore -> leave to Git
        |
        v
capture transaction:
  copy -> hash -> manifest -> brain git commit -> verify -> remove original/index
        |
        v
if unresolved review or error remains:
  block with remediation
else:
  allow project commit
```

### Review admission flow

```txt
new .ai/docs/new-plan.md appears
        |
        v
matches review glob
        |
        v
commit blocks with review command
        |
        v
agentbrain review --agent or manual review
        |
        v
KEEP decision creates admission receipt scoped to current HEAD
        |
        v
accepted file is staged when accepted_auto_stage=true
        |
        v
next pre-commit allows the path
        |
        v
project commit succeeds
        |
        v
file exists in HEAD and becomes durable forever
```

### Capture safety flow

```txt
source file in project
        |
        v
copy to transaction staging and hash
        |
        v
move to final brain artifact path
        |
        v
write manifest
        |
        v
git commit in brain repo
        |
        v
verify committed artifact hash
        |
        v
remove source from project and index
```

The deletion step is last. If any earlier step fails, the original file remains in the project and the project commit blocks.


## CLI command specification

### `agentbrain init`

Creates the central brain repo when absent.

Behavior:

- Resolve brain home.
- Create directory.
- Run `git init` if no brain `.git` exists.
- Write `README.md` and `schema/manifest-v1.json` if absent.
- Run a basic self-check.

Does not modify any project repo.

### `agentbrain init-project`

Creates a project config only when requested or when `--write` is supplied. The safest first-run behavior is to print the detected project ID and recommended config rather than silently writing policy.

Behavior:

- Resolve Git worktree root.
- Derive project ID.
- Print detected `HEAD`, branch, remote, and hook status.
- Optionally write `.agentbrain.yml`.

### `agentbrain scan`

Read-only command for classification.

Behavior:

- Load config.
- Discover candidates.
- Classify candidates.
- Print buckets: durable ignored, capture, review, deny, ignored.
- With `--json`, emit machine-readable candidates and decisions.

### `agentbrain sweep`

Applies automatic cleanup for deterministic captures.

Behavior:

- Capture hard-capture and soft-capture candidates.
- Block/report review and deny candidates.
- Never admit review files by itself.
- Never delete before verified brain capture.

Flags:

```bash
agentbrain sweep --dry-run
agentbrain sweep --apply
agentbrain sweep --json
```

`--dry-run` is the default for interactive terminal use until the project has installed hook enforcement. In hook mode, apply behavior is explicit through `agentbrain hook pre-commit`.

### `agentbrain review`

Resolves review candidates.

Behavior:

- Show review candidates with path, size, matched rule, and content preview.
- Allow decisions: keep, capture, delete when enabled, skip.
- `keep` writes an admission receipt and stages the file when configured.
- `capture` invokes the same capture transaction used by sweep.

Modes:

```bash
agentbrain review                 # interactive/manual
agentbrain review --agent          # configured command reviewer
agentbrain review --keep <path>    # direct path admission
agentbrain review --capture <path> # direct path capture
```

### `agentbrain hook pre-commit`

Non-interactive command invoked by Git hook.

Behavior:

- Prune stale receipts.
- Recover or block on incomplete transaction state according to config.
- Capture deterministic candidates.
- Allow receipt-backed review candidates.
- Auto-stage allowed review files if configured and if they still exist.
- Block unresolved review/deny/error states with a concise remediation message.

If the hook mutates the index by removing captured files or staging accepted review files, it should print a short summary. The project commit may proceed when the final index is clean under AgentBrain policy.

### `agentbrain install-hook`

Installs pre-commit and optional post-commit integration.

Behavior:

- Resolve `core.hooksPath`.
- Detect existing hooks.
- Apply configured install mode.
- Use an absolute binary path by default.
- Print exact installed files.

### `agentbrain search`, `grep`, `show`, and `restore`

Retrieval commands operate on committed brain manifests and artifacts.

Behavior:

- `search` uses the derived index when available and falls back to manifest scan.
- `grep` scans artifact text.
- `show` resolves an artifact ID or recent selection.
- `restore` copies an artifact back to a selected path without staging by default.

### `agentbrain recover`

Repairs interrupted capture transactions.

Behavior:

- Inspect transaction state.
- Inspect committed brain manifests.
- Verify artifact hashes.
- Remove project leftovers only when the current source hash matches the captured hash.
- Otherwise leave source untouched and report conflict.

## Architecture and file ownership

### Go module layout

```txt
agentbrain/
  cmd/agentbrain/
    main.go
  internal/app/
    app.go
    commands.go
  internal/brain/
    repo.go
    layout.go
    manifest.go
    runid.go
  internal/capture/
    transaction.go
    recovery.go
    remover.go
  internal/classify/
    classifier.go
    decision.go
    rules.go
  internal/config/
    config.go
    defaults.go
    loader.go
    validate.go
  internal/gitx/
    git.go
    project.go
    status.go
    hooks.go
  internal/hook/
    precommit.go
    installer.go
    messages.go
  internal/index/
    index.go
    jsonl.go
    scan.go
    sqlite.go
  internal/review/
    receipt.go
    manual.go
    command.go
    policy.go
  internal/search/
    grep.go
    query.go
    restore.go
  internal/fsx/
    paths.go
    copy.go
    hash.go
    lock.go
    atomic.go
  internal/platform/
    dirs.go
    shell.go
    windows.go
    posix.go
  internal/doctor/
    doctor.go
  testdata/
    fixtures/
```

### Package responsibilities

| package | owns | does not own |
| --- | --- | --- |
| `cmd/agentbrain` | CLI entrypoint and process exit codes | domain decisions |
| `internal/app` | command orchestration and dependency wiring | Git details, capture mechanics, review policy internals |
| `internal/config` | config schema, defaults, merge order, validation, glob compilation | candidate discovery or file mutation |
| `internal/gitx` | Git root detection, `HEAD` file set, staged additions, untracked files, hooks path resolution | classification policy |
| `internal/classify` | pure deterministic classification from candidate facts and compiled policy | filesystem mutation |
| `internal/capture` | two-phase capture, brain commit, source removal, transaction recovery | candidate discovery |
| `internal/brain` | brain repo initialization, project IDs, run IDs, manifest paths, commits | project Git state |
| `internal/review` | review receipts, receipt validation, manual/command reviewer adapters | classification rules outside review gates |
| `internal/hook` | pre-commit behavior, hook install/uninstall, agent-facing block messages | brain repo storage semantics |
| `internal/index` | manifest-derived index, rebuild, optional FTS | source of truth; manifests remain source of truth |
| `internal/search` | user-facing search/grep/show/restore operations | capture classification |
| `internal/fsx` | cross-platform safe file operations, hashing, locks, path guards | product policy |
| `internal/platform` | OS-specific dirs, shell scripts, path conventions | domain behavior |
| `internal/doctor` | environment checks and diagnostics | changing user data |

This ownership keeps the implementation small and avoids scattered conditionals. The classifier is pure and testable. Git integration is isolated. Capture has a single transaction path used by manual sweep and hook execution.


## Core API contracts

The implementation should keep these contracts stable so the CLI, hook, review, and search commands do not duplicate domain logic.

### Project context

```go
type ProjectContext struct {
    Root        string
    GitDir      string
    CommonDir   string
    HooksPath   string
    Head        string
    Branch      string
    RemoteURL   string
    ProjectID   string
    ProjectLabel string
}
```

`internal/gitx` owns this type and is the only package that shells out to Git for project identity.

### Scan result

```go
type ScanResult struct {
    Project    ProjectContext
    Candidates []CandidateDecision
    Summary    ScanSummary
}

type CandidateDecision struct {
    Candidate Candidate
    Decision  classify.Decision
}
```

`agentbrain scan`, `sweep`, `review`, and `hook pre-commit` should all consume the same `ScanResult` shape.

### Capture plan

```go
type CapturePlan struct {
    RunID     string
    Project   ProjectContext
    Items     []CaptureItem
    Mode      string // sweep | precommit | review
}

type CaptureItem struct {
    RelPath        string
    AbsPath        string
    Decision       classify.Decision
    WasStaged      bool
    RemoveAfterCommit bool
}
```

The plan is built after classification and before transaction start. It is serializable for diagnostics.

### Capture result

```go
type CaptureResult struct {
    RunID      string
    ManifestPath string
    BrainCommit string
    Captured   []CapturedArtifact
    Leftovers  []SourceLeftover
    Errors     []CaptureError
}
```

The hook should decide commit pass/fail from this result rather than inspecting capture internals.

### Review decision

```go
type ReviewDecision struct {
    Path     string
    Decision string // keep | capture | delete | skip
    Reason   string
}
```

Review providers return this simple shape. `internal/review` converts `keep` into receipts and `capture` into capture plans.

### Search result

```go
type SearchResult struct {
    ProjectID    string
    RunID        string
    ArtifactID   string
    OriginalPath string
    BrainPath    string
    Snippet      string
    Score        float64
}
```

Search results always include enough metadata for `show` and `restore` to act without re-querying ambiguous paths.

## Configuration design

### File names and locations

Project config:

```txt
<project-root>/.agentbrain.yml
```

Global config:

```txt
macOS/Linux: ~/.config/agentbrain/config.yml, or AGENTBRAIN_CONFIG
Windows: %AppData%\agentbrain\config.yml, or AGENTBRAIN_CONFIG
```

Brain home:

```txt
Default macOS/Linux: ~/.agentbrain
Default Windows: %USERPROFILE%\.agentbrain
Override: AGENTBRAIN_HOME
```

The project-local config is not a reverse `.gitignore`. It is an admission and capture policy for new candidate files. The config should never require listing every durable file because `HEAD` already defines durable project material.

### Merge order

1. Built-in defaults.
2. Global config.
3. Project config.
4. CLI flags.

Later layers override scalar values and append/replace rule groups based on explicit `mode` fields. To avoid surprising merges, rule groups default to append with a `replace_defaults: true` escape hatch.

### Schema sketch

```yaml
version: 1

project:
  id: null                    # default derived from git remote or root path hash
  label: null                 # optional display name

brain:
  home: null                  # default from AGENTBRAIN_HOME or platform default
  auto_commit: true
  auto_push: false            # false | best_effort | require
  max_file_size_mb: 25
  binary_capture: metadata    # metadata | copy | block

scan:
  include_untracked: true
  include_newly_staged: true
  include_ignored_hard_capture: true
  prune_dirs:
    - .git
    - node_modules
    - vendor
    - dist
    - build
    - target
    - .next
    - .cache

tracked:
  head_is_durable: true
  staged_new_files_are_not_durable: true

hard_capture:
  globs:
    - "**/*-debug.*"
    - "**/debug-*.*"
    - "**/*.log"
    - "**/*.trace"
    - "**/agent-notes*"
    - "**/scratch/**"

review:
  globs:
    - ".ai/docs/**/*.md"
    - "docs/**/*.md"
  mode: admission             # admission | content | strict
  receipt_scope: current_head # current_head | ttl | persistent
  accepted_auto_stage: true
  on_remaining: block         # block | command
  message: "Run `agentbrain review --agent`, or ask the user which review files should become durable."
  command: []                 # optional external reviewer command

soft_capture:
  globs:
    - "**/*.txt"
    - "**/notes.md"
    - "**/*.tmp"
    - "**/*.bak"

deny:
  globs:
    - ".env"
    - ".env.*"
    - "**/*secret*"
    - "**/*token*"
    - "**/*.pem"
    - "**/*.key"

hook:
  enabled: true
  fail_on_capture_error: true
  fail_on_recovery_required: true
  install_mode: wrap_existing # fail_if_existing | wrap_existing | print_only
```

### Glob semantics

- All matching uses normalized slash paths relative to the Git worktree root.
- `**` is supported consistently on all platforms.
- Pattern evaluation is case-sensitive by default, with optional case-insensitive mode for projects that require it.
- Glob matching is not Git ignore matching. The CLI can mention this plainly in docs to prevent the wrong mental model.

### Config parser implementation notes

`internal/config` should expose:

```go
type Config struct {
    Version int
    Project ProjectConfig
    Brain BrainConfig
    Scan ScanConfig
    Tracked TrackedConfig
    HardCapture RuleGroup
    Review ReviewConfig
    SoftCapture RuleGroup
    Deny RuleGroup
    Hook HookConfig
}

type CompiledConfig struct {
    Raw Config
    HardCapture Matcher
    Review Matcher
    SoftCapture Matcher
    Deny Matcher
    Prune Matcher
}
```

Validation rules:

- `version` must be supported.
- `hard_capture`, `review`, `soft_capture`, and `deny` patterns must compile.
- `deny` patterns are allowed to overlap with capture/review because deny has precedence.
- Warn, but do not fail, for broad review globs such as `.ai/docs/**` if hard-capture conventions are absent.
- Fail for config paths that are absolute in rule groups unless an explicit future extension supports them.

## Candidate discovery

AgentBrain should not scan the entire filesystem or classify every file in a project. Candidate discovery is intentionally narrow.

### Git-backed candidates

Use Git to find:

```txt
HEAD file set:
  git ls-tree -r -z --name-only HEAD

Newly staged additions:
  git diff --cached --name-only --diff-filter=A -z

Untracked, unignored files:
  git ls-files --others --exclude-standard -z
```

The scanner must treat newly staged additions as candidates. This closes the `git add .` bypass.

### Hard-capture convention walk

Some likely junk files may already be ignored by existing repo rules or global excludes. If AgentBrain only uses `git ls-files --others --exclude-standard`, those files remain in the project tree. To avoid leaving obvious conventioned junk behind, v1 should add a constrained file walk for hard-capture rules only:

```txt
walk project tree
prune configured directories
ignore files that exist in HEAD
match hard_capture rules only
add matches as candidates
```

This is intentionally not a broad ignored-file scanner. It catches files such as `auth-debug.ts` and `debug-output.log` without crawling `node_modules` or build outputs.

### Candidate facts

```go
type Candidate struct {
    RelPath         string
    AbsPath         string
    ExistsInHEAD    bool
    NewlyStaged     bool
    Untracked       bool
    FoundByHardWalk bool
    IsSymlink       bool
    SizeBytes       int64
    Mode            fs.FileMode
    WorktreeRoot    string
}
```

The classifier consumes `Candidate` values and returns decisions without touching disk.

## Classification decision model

```go
type DecisionKind string

const (
    DecisionDurableIgnore DecisionKind = "durable_ignore"
    DecisionDeny          DecisionKind = "deny"
    DecisionHardCapture   DecisionKind = "hard_capture"
    DecisionReview        DecisionKind = "review"
    DecisionReviewAllowed DecisionKind = "review_allowed"
    DecisionSoftCapture   DecisionKind = "soft_capture"
    DecisionIgnore        DecisionKind = "ignore"
)

type Decision struct {
    Kind          DecisionKind
    RelPath       string
    RuleGroup     string
    MatchedPattern string
    Reason        string
    RequiresBlock bool
}
```

Classification is pure:

```go
func Classify(candidate Candidate, cfg CompiledConfig, receipts review.ReceiptSet) Decision
```

Decision examples:

- `README.md`, exists in `HEAD`: `durable_ignore`.
- `notes.md`, untracked: `soft_capture`.
- `notes.md`, newly staged: `soft_capture`.
- `.ai/docs/new-plan.md`, untracked: `review`.
- `.ai/docs/new-plan.md`, accepted receipt for current `HEAD`: `review_allowed`.
- `.ai/docs/auth-debug.md`, untracked: `hard_capture` because hard capture outranks review.
- `.env.local`, untracked: `deny`.

## Brain repo layout

### Goals

- One central git repo for all projects.
- Human-browsable enough to be useful.
- Cross-platform path-safe.
- Manifest source of truth.
- Grep/search-friendly artifact files.
- Able to restore original project-relative paths.
- Able to rebuild indexes from committed manifests.

### Proposed layout

```txt
~/.agentbrain/
  .git/
  README.md
  schema/
    manifest-v1.json
  projects/
    <project-id>/
      project.json
      runs/
        <run-id>/
          manifest.json
          summary.md
          artifacts/
            <artifact-id>__<safe-basename>
  refs/
    latest.json
```

The brain repo itself contains durable artifacts and manifests. Derived indexes should live outside the committed tree by default:

```txt
macOS/Linux: ~/.local/state/agentbrain/index.sqlite or ~/.agentbrain-state/index.sqlite
Windows: %LocalAppData%\agentbrain\index.sqlite
```

The index can always be rebuilt from manifests and artifact files, so it is not the source of truth.

### Project ID

Project ID resolution order:

1. `project.id` from `.agentbrain.yml`.
2. Hash of Git remote URL plus root basename.
3. Hash of absolute project root plus root basename.

Format:

```txt
<safe-basename>-<12-char-hash>
```

Example:

```txt
reflection-backend-6f2a1c9d44b8
```

This avoids collisions while keeping paths readable.

### Run ID

A capture run ID:

```txt
YYYYMMDDTHHMMSSZ-<agent-or-mode>-<6-char-random>
```

Examples:

```txt
20260528T153012Z-precommit-a81c2f
20260528T153200Z-sweep-d9e411
```

### Artifact ID

Artifact path:

```txt
projects/<project-id>/runs/<run-id>/artifacts/<path-hash>__<safe-basename>
```

The `path-hash` is derived from the original normalized relative path. The basename is sanitized for cross-platform checkout. This protects the brain repo from path collisions, Windows reserved names, separators, colons, and path length issues while keeping artifacts somewhat readable.

### Manifest schema sketch

```json
{
  "schema_version": 1,
  "run_id": "20260528T153012Z-precommit-a81c2f",
  "project": {
    "id": "my-app-6f2a1c9d44b8",
    "label": "my-app",
    "root": "/Users/example/projects/my-app",
    "git_head": "a1b2c3d4",
    "git_branch": "feature/agentbrain"
  },
  "mode": "precommit",
  "started_at": "2026-05-28T15:30:12Z",
  "completed_at": "2026-05-28T15:30:13Z",
  "artifacts": [
    {
      "id": "7b4d3a10__auth-debug.ts",
      "original_path": "auth-debug.ts",
      "brain_path": "projects/my-app-6f2a1c9d44b8/runs/20260528T153012Z-precommit-a81c2f/artifacts/7b4d3a10__auth-debug.ts",
      "classification": "hard_capture",
      "matched_pattern": "**/*-debug.*",
      "sha256": "...",
      "size_bytes": 1204,
      "mime_hint": "text/plain",
      "was_staged": true,
      "source_removed": true
    }
  ],
  "reviews": [
    {
      "original_path": ".ai/docs/new-plan.md",
      "decision": "allow_durable_path",
      "receipt_id": "..."
    }
  ],
  "denied": [],
  "errors": []
}
```


## Data model details

### Brain project record

`project.json` is committed inside each project directory in the brain repo.

```json
{
  "schema_version": 1,
  "project_id": "my-app-6f2a1c9d44b8",
  "label": "my-app",
  "first_seen_at": "2026-05-28T15:30:12Z",
  "sources": [
    {
      "kind": "git_remote",
      "value_hash": "sha256:...",
      "display": "git@github.com:example/my-app.git"
    },
    {
      "kind": "root_basename",
      "display": "my-app"
    }
  ]
}
```

The remote URL can be stored as display text or hashed-only depending on privacy configuration. The project ID must remain stable after first creation unless explicitly migrated.

### Artifact metadata

```go
type Artifact struct {
    ID             string
    OriginalPath   string
    BrainPath      string
    Classification string
    MatchedPattern string
    SHA256         string
    SizeBytes      int64
    MimeHint       string
    WasStaged      bool
    SourceRemoved  bool
    CapturedAt     time.Time
}
```

`OriginalPath` is always slash-normalized relative to the original project root. `BrainPath` is always slash-normalized relative to brain root.

### Transaction state

```json
{
  "schema_version": 1,
  "txn_id": "txn_20260528T153012Z_a81c2f",
  "run_id": "20260528T153012Z-precommit-a81c2f",
  "project_id": "my-app-6f2a1c9d44b8",
  "phase": "brain_committed",
  "brain_commit": "abc123",
  "items": [
    {
      "path": "auth-debug.ts",
      "sha256": "...",
      "staged_path": "...",
      "final_brain_path": "...",
      "source_removed": false
    }
  ]
}
```

Allowed phases:

```txt
planned
staged
manifest_written
brain_committed
source_cleanup_started
complete
failed
```

Recovery is phase-driven. Phases are written after each durable step, not after speculative work.

## Capture transaction design

### Requirements

- Never lose a project file because capture partially failed.
- Capture and hook execution must be idempotent.
- If the brain repo commit fails, the project file remains in place and the project commit blocks.
- If source deletion fails after brain commit, a later recovery/sweep can complete cleanup without duplicating artifacts.
- Staged candidate files must be removed from the Git index after capture.

### Transaction phases

```txt
1. Acquire locks.
2. Build capture plan.
3. Copy each source to transaction staging.
4. Hash source and staged copy.
5. Move staged copies into final brain run path.
6. Write manifest.
7. Git add and commit brain run.
8. Verify committed artifact hashes.
9. Remove captured files from project index/worktree.
10. Update manifest/source removal status or write recovery state.
11. Release locks.
```

### Locks

Use advisory lock files:

```txt
<brain-home>/.agentbrain-lock
<git-dir>/agentbrain/project.lock
```

The brain lock serializes central repo commits. The project lock serializes capture/removal in a single project. Locking is best-effort but should be strict enough to prevent two pre-commit hooks from trying to capture and remove the same file at once.

### Staging paths

Transaction state should be outside the committed brain tree or under an uncommitted state directory:

```txt
~/.agentbrain-state/txns/<txn-id>/
  txn.json
  staged/
```

Do not rely on the brain Git commit as the only transaction state. `agentbrain recover` reads transaction state and committed manifests to reconcile partial work.

### Hash stability

For each file:

1. Stat file.
2. Open and copy to staging while hashing.
3. Stat file again.
4. If size/modtime changed during copy, re-hash source or abort with a clear block message.
5. Hash staged copy.
6. Source and staged hash must match.

This prevents deleting a file whose content changed while capture was reading it.

### Brain commit

Commit message format:

```txt
capture(<project-label>): <N> artifact(s) from <mode> <run-id>
```

Example:

```txt
capture(my-app): 3 artifacts from precommit 20260528T153012Z-precommit-a81c2f
```

If `brain.auto_push` is enabled:

- `false`: do not push automatically.
- `best_effort`: attempt push; warn on failure; do not block project commit after local capture commit succeeds.
- `require`: fail capture if push fails; use only when users prefer remote durability over commit availability.

Default should be `false` to avoid network flakiness blocking project commits.

### Removing project originals

For each captured file:

- If newly staged: remove from index and worktree after brain commit. Implementation can use Git plumbing or a careful sequence equivalent to `git rm --cached --force -- <path>` followed by file deletion.
- If untracked: remove from worktree.
- If found by hard-capture convention walk and ignored by Git: remove from worktree.
- If deletion fails: leave file, report recovery required, and block commit by default.

Captured files should not remain in the project as empty stubs. Empty stubs would preserve pollution and could confuse agents/tools.

### Idempotency and recovery

If the same file with the same hash was captured in a committed manifest but the source remains in the project, a later `sweep` or hook should not create a duplicate artifact. It should report:

```txt
already captured; removing remaining project copy
```

If the source hash differs from the committed manifest, treat it as a new candidate and capture again or require review according to current rules.

`agentbrain recover` should handle:

- staged transaction exists but no brain commit: leave source in place; remove abandoned staged copy or retry capture.
- brain commit exists but source remains: verify hash, then remove or ask based on config.
- manifest exists with `source_removed=false`: verify current source hash before cleanup.
- brain repo has uncommitted transaction files: fail fast and explain manual recovery command.

## Review receipt design

### Review purpose

Review decides whether a new path is allowed to become durable project material. By default it is not a byte-level review.

The default receipt semantics:

```txt
Allow this project-relative path to pass the next commit as a durable path, as long as the receipt is still scoped to the current HEAD.
```

### Storage

Receipts should not be committed to the project. Store them inside the Git metadata directory using Git path resolution:

```txt
git rev-parse --git-path agentbrain/review-receipts.json
```

This handles normal repos and worktrees better than assuming `.git` is always a directory.

### Receipt schema

```json
{
  "schema_version": 1,
  "project_id": "my-app-6f2a1c9d44b8",
  "head": "a1b2c3d4",
  "receipts": [
    {
      "id": "rvw_20260528T153022Z_9c1d",
      "path": ".ai/docs/new-plan.md",
      "decision": "allow_durable_path",
      "mode": "admission",
      "created_at": "2026-05-28T15:30:22Z",
      "accepted_by": "manual",
      "initial_sha256": "...",
      "enforce_sha256": false,
      "auto_stage": true
    }
  ]
}
```

### Receipt validation

Default admission validation:

- Receipt path must match candidate path.
- Receipt `head` must equal current `HEAD` by default.
- Receipt decision must be `allow_durable_path`.
- File must still match a review rule or be explicitly referenced by receipt.
- Content hash is recorded for audit but not enforced by default.

Strict validation when configured:

- `content` mode warns if content changed after review but does not block.
- `strict` mode blocks if current hash differs from receipt hash.

### Receipt lifecycle

- `agentbrain review` creates or updates receipts.
- If `review.accepted_auto_stage=true`, review acceptance stages the file immediately.
- `agentbrain hook pre-commit` allows review candidates with valid receipts.
- A post-commit cleanup hook is optional but recommended. It prunes receipts after any successful commit.
- Pre-commit also prunes receipts whose `head` differs from current `HEAD`, whose path no longer exists, or whose project ID mismatches.

This prevents stale path approvals from lingering across branches or later commits.

## Hook design

### Installation behavior

`agentbrain install-hook` should:

1. Resolve project Git dir and hooks path.
2. Detect `core.hooksPath` and honor it.
3. Detect existing `pre-commit` hook.
4. Based on `hook.install_mode`:
   - `fail_if_existing`: refuse and print manual integration instructions.
   - `wrap_existing`: move existing hook to an AgentBrain-managed backup and install a dispatcher that runs AgentBrain first, then the previous hook if AgentBrain succeeds.
   - `print_only`: print hook script to stdout.
5. Install optional post-commit cleanup hook for review receipt pruning.

### Hook script shape

Git hooks are commonly executed as shell scripts even on Git for Windows. The installer should write a portable `sh` script that calls the absolute path to the installed `agentbrain` binary when possible:

```sh
#!/bin/sh
exec "/absolute/path/to/agentbrain" hook pre-commit "$@"
```

If absolute path installation is not desired, use:

```sh
#!/bin/sh
exec agentbrain hook pre-commit "$@"
```

`agentbrain doctor` should warn when the hook references a binary path that no longer exists.

### Hook exit codes

| exit | meaning |
| --- | --- |
| 0 | clean; commit may continue |
| 1 | review items remain, deny items exist, capture failed, or recovery is required |
| 2 | config error |
| 3 | environment error, such as not a Git worktree |
| 4 | brain repo error |

### Agent-facing block message

When review items remain, the message should be explicit and copyable:

```txt
AgentBrain blocked this commit because new durable-looking files need admission review.

Review candidates:
  .ai/docs/new-plan.md

To resolve:
  agentbrain review --agent

Policy:
  KEEP only if the file should become committed project material.
  CAPTURE if it is scratch notes, debug output, temporary analysis, or agent reasoning.
  When unsure, capture.
```

For capture failures:

```txt
AgentBrain did not remove project files because the brain capture transaction did not complete.
Original files remain in the project. Run:
  agentbrain recover
  agentbrain sweep
```

### Existing hooks

AgentBrain should run before existing hooks by default. Reason: it removes scratch artifacts from the index/worktree before linters, formatters, or tests inspect staged files. If teams prefer otherwise, manual hook composition can run AgentBrain later, but the default should optimize for cleanup first.

## Review command/provider interface

The core should not know about a specific LLM, local agent, or chat tool. It should pass a narrow JSON request to an external command and read JSON decisions.

### Request shape

```json
{
  "schema_version": 1,
  "project_id": "my-app-6f2a1c9d44b8",
  "head": "a1b2c3d4",
  "review_policy": "admission",
  "instruction": "Decide whether each file should become durable project material or be captured into AgentBrain. When unsure, capture.",
  "items": [
    {
      "path": ".ai/docs/new-plan.md",
      "size_bytes": 3200,
      "matched_pattern": ".ai/docs/**/*.md",
      "content_preview": "..."
    }
  ]
}
```

### Response shape

```json
{
  "schema_version": 1,
  "decisions": [
    {
      "path": ".ai/docs/new-plan.md",
      "decision": "keep",
      "reason": "Durable implementation design doc intended for project history."
    }
  ]
}
```

Allowed decisions:

- `keep`: create admission receipt and optionally stage.
- `capture`: capture to brain and remove from project.
- `delete`: delete only if explicitly enabled; default CLI should make delete harder than capture.
- `skip`: leave unresolved and keep blocking.

The default uncertainty policy is `capture`, because capture preserves content outside the repo.


## Agent-facing messages and reviewer prompt

The hook should optimize for agents as much as humans. Messages must be short, structured, and command-oriented.

### Review block message template

```txt
AgentBrain blocked commit: review required for new durable-looking files.

Review candidates:
  .ai/docs/new-plan.md

Resolve with one of:
  agentbrain review --agent
  agentbrain review

Decision policy:
  KEEP only if the file should become committed project material.
  CAPTURE if it is scratch notes, temporary analysis, debug output, or agent reasoning.
  When unsure, capture.
```

### Deny block message template

```txt
AgentBrain blocked commit: sensitive-looking file matched deny policy.

Denied candidates:
  .env.local matched .env.*

AgentBrain did not copy this file into the brain repo.
Resolve manually before committing.
```

### Capture summary template

```txt
AgentBrain captured 3 scratch artifact(s) into the brain repo.

Captured:
  notes.md -> run 20260528T153012Z-precommit-a81c2f
  auth-debug.ts -> run 20260528T153012Z-precommit-a81c2f
  debug-output.log -> run 20260528T153012Z-precommit-a81c2f

Project copies were removed after verified brain commit abc123.
```

### Default reviewer instruction

```txt
You are reviewing new files that match AgentBrain review rules.
For each file, decide whether it should become durable project material.

Return KEEP only when the file is intended to be committed and useful to future maintainers.
Return CAPTURE for scratch notes, temporary plans, debug output, repro scripts, agent reasoning, exploratory analysis, or uncertain cases.
Return SKIP only when there is not enough information to decide.
Do not return DELETE unless deletion is explicitly enabled by configuration.
```

## Search and retrieval design

### Source of truth

Committed brain manifests and artifact files are the source of truth. Indexes are derived.

### v1 commands

```bash
agentbrain grep "OpenTelemetry span"
agentbrain search "pdf export timing"
agentbrain recent --project current
agentbrain show <artifact-id>
agentbrain restore <artifact-id> --to ./repro-debug.ts
agentbrain index rebuild
```

### Index layers

1. Manifest scan: always available; no extra dependencies.
2. Text grep: scans artifact files in the brain repo.
3. JSONL index: tracks project, run, artifact path, classification, hashes, and timestamps.
4. Optional SQLite FTS index: improves search quality while remaining rebuildable.

For a simple cross-platform Go binary, the first implementation can start with manifest scan + Go-based text search, then add a pure-Go SQLite-backed index later. The interface should still be designed now:

```go
type Index interface {
    AddRun(ctx context.Context, manifest brain.Manifest) error
    Rebuild(ctx context.Context) error
    Search(ctx context.Context, q Query) ([]Result, error)
}
```

### Restore behavior

`agentbrain restore` should:

- Resolve artifact by ID, run ID, path, or search selection.
- Default restore target to the original project-relative path if run context matches current project.
- Refuse to overwrite existing files unless `--force` is provided.
- Preserve original file mode when safe.
- Never automatically stage restored files.

## Proposed design decision ledger

| id | decision | location | reason | assumption | related baseline ids |
| --- | --- | --- | --- | --- | --- |
| D1 | Implement AgentBrain as a normal Go CLI, not a virtual filesystem. | whole application | Reduces cross-platform risk and matches narrowed pain point. | Candidate capture solves the primary repo pollution problem. | B1 |
| D2 | Use `.agentbrain.yml` as a small classification policy, not a durable-file inventory. | `internal/config` | Avoids gitignore-shaped maintenance while allowing review/capture customization. | `HEAD` defines existing durability. | B2, B3 |
| D3 | Treat files present in `HEAD` as durable and ignore them. | `internal/gitx`, `internal/classify` | Prevents existing project files from entering AgentBrain scope. | Git `HEAD` is available for hook-supported projects. | B3 |
| D4 | Treat newly staged additions as candidates, not durable files. | `internal/gitx/status.go`, `internal/classify` | Prevents `git add .` from bypassing cleanup/review. | The scanner can query staged additions before commit. | B3, B6 |
| D5 | Evaluate `deny > hard_capture > review > soft_capture > ignore` after the `HEAD` durability check. | `internal/classify` | Gives deterministic behavior and lets conventions bypass review zones. | Rule overlaps are expected and must be resolved by precedence. | B5 |
| D6 | Use admission-based review receipts by default. | `internal/review` | Avoids change-level review churn and matches desired UX. | Path admission is sufficient for normal durable-doc decisions. | B4, B7 |
| D7 | Scope review receipts to current `HEAD` and prune stale receipts. | `internal/review`, optional post-commit hook | Prevents stale approvals from allowing unrelated future files. | Commit success changes `HEAD`; old receipts can be invalidated. | B7 |
| D8 | Store receipts in Git metadata via `git rev-parse --git-path`. | `internal/review/receipt.go` | Avoids committing receipts and supports worktrees better than hardcoded `.git`. | Git metadata path resolution is available. | B7 |
| D9 | Install a pre-commit hook that runs cleanup and blocks unresolved review/deny/error cases. | `internal/hook` | Makes repo cleanliness automatic at commit boundary. | Users install hooks in projects where enforcement is desired. | B6 |
| D10 | Add optional post-commit receipt cleanup. | `internal/hook` | Keeps admission receipts from lingering. | Post-commit hook installation is acceptable alongside pre-commit. | B7 |
| D11 | Capture through a two-phase transaction: copy/hash/manifest/brain commit/verify/remove. | `internal/capture` | Prevents file loss between project and brain. | Local brain Git commit is the durability point. | B8 |
| D12 | Use one central local brain repo with project IDs and run manifests. | `internal/brain` | Matches the "one big brain" product idea. | Project labels and run metadata are sufficient for organization. | B8 |
| D13 | Keep derived search indexes rebuildable and outside the committed brain tree by default. | `internal/index` | Avoids committing machine-specific databases while preserving portability. | Manifests are complete enough to rebuild indexes. | B8 |
| D14 | Provide a provider-neutral reviewer command interface. | `internal/review/command.go` | Supports human, local agent, or other agent review without vendor coupling. | Review decisions can be expressed as JSON. | B6, B7 |
| D15 | Add a constrained hard-capture walk to catch ignored conventioned junk without scanning build/vendor directories. | `internal/gitx/status.go`, `internal/fsx` | Existing ignore rules might otherwise leave obvious junk in the worktree. | Hard-capture patterns are narrow enough to walk safely. | B2, B5 |
| D16 | Make source deletion idempotent and recovery-aware. | `internal/capture/recovery.go` | Avoids duplicate captures and handles interrupted cleanup. | Manifests and transaction state can identify previous captures. | B6, B8 |
| D17 | Honor `core.hooksPath` and safely wrap existing hooks. | `internal/hook/installer.go` | Real projects often already have hooks. | Shell hook scripts are acceptable for Git on supported OSes. | B6 |
| D18 | Default remote push to off/manual. | `internal/brain/repo.go` | Network failures should not block local project commits after local durability is achieved. | Local Git commit is enough for default durability. | B8 |
| D19 | Provide `agentbrain adopt` before strict hook use. | `internal/app`, `internal/capture` | Cleans old junk once and avoids surprising first-commit blocks. | Projects may already contain unmanaged scratch artifacts. | B6 |
| D20 | Explicitly record unavailable repo evidence in the design and final audit. | design document | Avoids inventing Git status or ignore behavior. | No real repo is mounted in this sandbox. | B9, B10 |
| D21 | Define stable core API contracts for project context, scan result, capture plan, review decision, and search result. | Core API contracts section / internal packages | Keeps CLI, hook, sweep, review, and search from inventing parallel data shapes. | The Go implementation can keep domain data structures package-internal but stable across commands. | B6, B8 |
| D22 | Specify command behavior separately from package ownership. | CLI command specification section / internal/app | Makes UX and implementation test boundaries explicit. | Commands can share the same domain pipeline while exposing different safety defaults. | B6, B7 |
| D23 | Treat deny rules, reviewer previews, and remote push as explicit privacy controls. | Privacy and safety guardrails section / internal/review / internal/brain | Prevents AgentBrain from becoming an accidental secret-preservation or exfiltration path. | Pattern-based deny rules are useful but not a complete secret scanner. | B8 |
| D24 | Track false-green risks as explicit implementation validation targets. | False-green risks section / validation plan | Prevents demos from passing while violating the core product invariant. | Future implementation can translate each false-green into tests or smoke probes. | B9 |
| D25 | Separate sandbox-validated probes from user-side repo validation. | User-side validation still required section / final audit | Prevents the document from overstating what was verified here. | The user can run future validation inside real repos. | B10 |
| D26 | Make manifests and transaction state explicit serializable data models. | Data model details section / internal/brain / internal/capture | Recovery, indexing, search, and audit need stable persisted shapes. | JSON schemas can evolve by schema version. | B8 |
| D27 | Record rejected alternatives so scope does not creep back toward ShadowFS or ignore-list tooling. | Rejected alternatives section | Keeps v1 implementation aligned with the narrowed product boundary. | Future expansions should be deliberate separate modes, not accidental complexity. | B1, B2 |
| D28 | Standardize agent-facing hook messages and reviewer instructions. | Agent-facing messages and reviewer prompt section / internal/hook/messages.go | Agents need concise remediation commands and consistent review policy. | Message templates can be customized but defaults should be strong. | B6, B7 |
| D29 | Prioritize implementation risks into P0/P1/P2 proof targets. | Risk priority for implementation planning section | Helps implementation sequence focus on correctness before polish. | Risk priority can be adjusted after first prototype evidence. | B9 |

## Compression review

| review id | decision id | trigger | finding | action | design update required |
| --- | --- | --- | --- | --- | --- |
| C1 | B1 | Scope pressure from full ShadowFS to simple artifact capture | A virtual filesystem would add platform-specific complexity unrelated to the main pain point. | rewrite | Final design uses normal CLI scans, hooks, and capture transactions. |
| C2 | B2 | User rejected gitignore-shaped handling | A keep-list model would reintroduce the maintenance burden the tool exists to remove. | rewrite | Config is framed as classification policy; `HEAD` supplies durable file inventory. |
| C3 | B3 | Git staging can masquerade as tracked state | Treating staged files as durable would let `git add .` bypass cleanup. | rewrite | Scanner includes newly staged additions as candidates. |
| C4 | B4 | Content-hash review would force change-level reviews | Hash enforcement by default would create review loops. | rewrite | Receipts are admission-based by default; strict hash mode is opt-in. |
| C5 | B5 | Review directories can contain conventioned scratch files | Review-first precedence would still burden the user with obvious debug files. | rewrite | Hard-capture rules outrank review rules. |
| C6 | B6 | Hook must both fix and block | A hook that only reports would not keep repos clean; a hook that silently reviews would be too magical. | split | Hook auto-captures deterministic files, blocks ambiguous files, and delegates review to explicit commands. |
| C7 | B7 | Accepted review must not loop but must not become permanent stale approval | Persistent path receipts could allow unrelated future junk at the same path. | rewrite | Receipts are scoped to current `HEAD` and pruned after commit/head change. |
| C8 | B8 | One brain repo may mix files from many projects | A flat layout would become hard to search/restore. | rewrite | Brain layout uses project IDs, run IDs, manifests, and artifact IDs. |
| C9 | B9 | Uploaded workflow requires design evidence | A normal answer would not satisfy the requested workflow. | keep | Document includes baseline inventory, decision ledger, compression review, validation, and elapsed audit. |
| C10 | B10 | No real repo is available | Repo-specific claims would be invented. | keep | Document marks Git policy verification as unavailable and lists user-side validation. |
| C11 | D2 | Config could drift back into durable file inventory | Manual exact durable file lists would recreate the problem. | keep | Config examples omit durable exact files; committed `HEAD` is the durable list. |
| C12 | D5 | Classifier precedence carries most correctness | If precedence is scattered, hook/sweep/review can disagree. | merge | All commands use one pure classifier implementation. |
| C13 | D11 | Capture transaction and hook cleanup are tightly coupled | A separate hook deletion path would risk file loss. | merge | Hook uses the same capture transaction as manual sweep. |
| C14 | D13 | Git-backed brain and derived indexes are different persistence concerns | Committing SQLite or cache data would pollute the brain repo. | split | Manifests/artifacts are committed; indexes are rebuildable local state. |
| C15 | D15 | Hard-capture walk can grow into broad ignored-file scanning | Broad scanning would create performance and noise problems. | keep | Walk only applies hard-capture rules and prunes heavy directories. |
| C16 | D17 | Existing hook wrapping is inherently project-specific | Fully automatic wrapping could damage custom hooks. | defer | Future implementation owner must make wrapping safe with backups, dry-run, and `print_only`; risk is hook integration surprise. |
| C17 | D1 | CLI architecture overlaps with B1 scope rewrite | Normal CLI is the simplest implementation shape for the narrowed product. | keep | Keep Go CLI boundary and avoid filesystem virtualization. |
| C18 | D3 | `HEAD` durability is repeated in config, scanner, and classifier | Repeating the concept in multiple packages risks drift. | merge | `internal/gitx` computes `ExistsInHEAD`; `internal/classify` owns the single durability check. |
| C19 | D4 | Staged additions and untracked files enter the same classification path | Separate staged/untracked handling would duplicate policy. | merge | Scanner annotates candidate source; classifier evaluates both through one path. |
| C20 | D6 | Admission receipts could become a second review policy system | Receipt behavior should be owned by review policy, not hook-specific code. | keep | Keep receipt validation in `internal/review`; hook consumes only validation result. |
| C21 | D7 | Receipt pruning touches pre-commit and post-commit lifecycle | Duplicated pruning logic could disagree. | merge | Implement one receipt pruning service called by both hook phases. |
| C22 | D8 | Git metadata storage could leak Git path assumptions | Direct `.git` path assumptions would fail with worktrees. | keep | Use Git path resolution through `internal/gitx`. |
| C23 | D9 | Hook behavior could duplicate manual `sweep` behavior | Two cleanup paths would create false greens. | merge | Hook invokes same scan/classify/capture pipeline as `sweep`. |
| C24 | D10 | Optional post-commit hook adds lifecycle complexity | Receipt pruning is useful but not required for core capture. | keep | Keep post-commit hook optional; pre-commit still prunes stale receipts. |
| C25 | D12 | One central brain repo may become a global coupling point | Sharding would complicate v1 and reduce search value. | keep | Keep one local brain repo, with future sharding only if scale demands it. |
| C26 | D14 | Reviewer command can become vendor-specific | Embedding a specific agent would reduce portability. | keep | Keep JSON command provider boundary. |
| C27 | D16 | Recovery-aware deletion overlaps with transaction phases | Separate recovery and deletion implementations could conflict. | merge | Source removal writes transaction state consumed by recovery. |
| C28 | D18 | Remote push durability can conflict with local commit UX | Requiring remote push by default would make commits flaky. | keep | Keep auto-push off by default with explicit stricter modes. |
| C29 | D19 | Adopt command could duplicate sweep behavior | A separate adoption implementation would add parallel cleanup logic. | merge | `adopt` should be a workflow wrapper around scan/review/sweep with baseline-friendly prompts. |
| C30 | D20 | Design audit and final response both report unavailable repo evidence | Duplicating evidence is acceptable because one is artifact evidence and one is closeout. | keep | Keep document caveat and final response caveat aligned. |
| C31 | D21 | Core commands need shared data contracts | Without shared contracts, hook and sweep can grow separate models. | keep | Keep API contracts as the shared command boundary. |
| C32 | D22 | Command UX can drift from package ownership | Documenting commands separately prevents package layout from becoming the only spec. | keep | Keep command specification and use package ownership to implement it. |
| C33 | D23 | Brain repo may be pushed remotely and reviewer commands may see previews | Security behavior cannot be an afterthought in an artifact-preservation tool. | keep | Keep deny-first policy and remote/reviewer privacy controls in v1 design. |
| C34 | D24 | The workflow requires validation against false greens | Without explicit false-green risks, implementation can satisfy happy paths and miss bypasses. | keep | Keep false-green table and map each risk to validation gates. |
| C35 | D25 | No real repo is mounted in the sandbox | Treating temp probes as repo validation would overclaim. | keep | Keep a separate user-side validation checklist. |
| C36 | D26 | Capture, recovery, and search all depend on manifest fields | Implicit metadata would force reverse engineering later. | keep | Keep explicit serializable data models with schema versions. |
| C37 | D27 | Earlier design paths are tempting but over-scoped | Without explicit rejection, implementation may drift back to ShadowFS or ignore-list semantics. | keep | Keep rejected alternatives as scope guardrails. |
| C38 | D28 | Hook output is part of the agent UX | Vague hook failures would cause loops or bad fixes. | keep | Keep structured messages and default reviewer instruction. |
| C39 | D29 | The implementation sequence needs risk ordering | Without priorities, lower-value search work could precede safety-critical capture tests. | keep | Keep P0/P1/P2 risk table tied to first proofs. |

Applied compression actions:

- Replaced virtual filesystem scope with CLI/hook/capture scope.
- Replaced durable keep-list config with `HEAD`-based durability.
- Split deterministic cleanup from ambiguous review.
- Merged hook cleanup and manual sweep through the same capture transaction.
- Split committed brain artifacts from rebuildable local indexes.
- Deferred only the exact existing-hook wrapping ergonomics, with an implementation safety requirement.

## State, replay, and lifecycle considerations

### State stores

| state | path | committed? | purpose |
| --- | --- | --- | --- |
| Brain artifacts | `~/.agentbrain/projects/.../artifacts/...` | yes | Durable captured files. |
| Brain manifests | `~/.agentbrain/projects/.../manifest.json` | yes | Source of truth for captures. |
| Project review receipts | Git metadata path `agentbrain/review-receipts.json` | no | Admission bridge until commit. |
| Transaction state | `~/.agentbrain-state/txns/...` | no | Recovery for interrupted capture. |
| Search index | `~/.agentbrain-state/index.sqlite` or equivalent | no | Rebuildable search acceleration. |
| Hook scripts | Git hooks path | no | Commit-time enforcement. |

### Lifecycle

```txt
init:
  create brain repo if missing
  write global defaults if requested

init-project:
  create .agentbrain.yml only if requested
  validate project Git state

scan:
  discover candidates
  classify
  print decisions

review:
  classify review candidates
  obtain decisions
  create receipts for keep decisions
  capture capture decisions
  optionally stage keep decisions

pre-commit:
  recover/prune stale state
  capture deterministic candidates
  allow receipt-backed review files
  block unresolved review/deny/error conditions

post-commit:
  prune stale receipts
  optionally refresh index

search:
  query manifests/artifacts/index

restore:
  copy selected brain artifact back to target path
```

### Replay/recovery

The design must support these replay operations:

- Rebuild project/run index from committed manifests.
- Re-run capture safely after a hook failure.
- Remove source leftovers for already-captured artifacts.
- Restore a captured artifact to its original path or selected path.
- Recreate brain search index from scratch.

## UI / command / platform considerations

### Command UX principles

- Commands should be safe by default.
- Destructive project cleanup only happens after verified brain durability.
- `scan` never mutates state.
- `sweep` mutates only automatic capture candidates unless flags allow review actions.
- `review` is explicit and produces admission receipts.
- Hook output should be terse, copyable, and agent-readable.

### Cross-platform details

- Normalize all project-relative paths to slash form internally.
- Use `filepath` only at OS boundary layers.
- Sanitize brain artifact filenames for Windows portability.
- Use Git metadata path resolution instead of assuming `.git` is a directory.
- Install hook scripts that work with Git's shell hook execution model; expose `print_only` for teams that need custom integration.
- Avoid symlink traversal outside project root.
- Respect configured size caps and binary policy.
- Keep indexes outside the committed brain repo to avoid cross-machine conflict.

### Exit behavior

- Commands must use stable exit codes so agents can interpret results.
- Hook block messages should list exact paths and exact remediation commands.
- JSON output mode should be available for agents:

```bash
agentbrain scan --json
agentbrain review --json
agentbrain hook pre-commit --json
```


## Privacy and safety guardrails

AgentBrain can become sensitive because it preserves artifacts that agents create while debugging real systems. The design therefore treats deny rules and remote push behavior as first-class safety controls.

### Deny-first policy

Deny rules outrank capture and review. Matching files are not copied to the brain repo, not summarized, and not sent to a reviewer command by default. The hook blocks with a message that the user or agent must resolve the file manually.

Default deny rules should cover common secret names and key material, but the CLI must make clear that pattern-based secret detection is not comprehensive. Teams with stricter requirements should add a scanner integration later, but v1 should not vendor-lock to a specific secret scanning tool.

### Reviewer privacy

Review providers may receive content previews. Therefore:

- manual review can show previews locally;
- command review should receive only bounded previews by default;
- full file content should require `review.command_full_content: true` or an equivalent explicit setting;
- deny matches should not be sent to command review.

### Remote push safety

Brain repo remote push is disabled by default. Users can opt into best-effort or required push. The design should warn when remote push is enabled and binary capture is enabled, because screenshots/logs can carry sensitive content.

### Auditability

Every capture manifest records:

- original project path;
- classification decision;
- matched rule;
- source hash;
- whether the file was staged;
- whether source removal succeeded;
- brain commit hash.

This gives the user a trail without keeping junk in the project repo.

## Edge cases and failure modes

| case | risk | required behavior |
| --- | --- | --- |
| Agent runs `git add .` | Junk enters index before hook | Newly staged additions remain candidates; capture removes from index/worktree. |
| Conventioned file inside review dir | Review burden remains | Hard capture outranks review. |
| New durable doc under review glob | Commit blocked until admission | `agentbrain review` creates receipt and stages when configured. |
| Accepted doc edited before commit | Change-level loop if strict by default | Admission mode allows commit; strict hash mode opt-in. |
| Receipt survives branch/head change | Stale approval | Receipt scoped to current `HEAD`; prune on mismatch. |
| Brain commit fails | File loss if original deleted | Original remains; project commit blocks. |
| Crash after brain commit before deletion | Duplicate captures or leftover junk | Recovery detects manifest/hash and removes leftover or reports mismatch. |
| Existing `.gitignore` already ignores logs | AgentBrain might miss ignored junk | Constrained hard-capture walk catches narrow conventions while pruning heavy dirs. |
| Secret-looking file matches capture | Sensitive data enters brain remote | Deny outranks capture/review; block and do not preserve. |
| Very large screenshot/video | Brain repo bloat | Size caps and binary policy decide metadata/copy/block. |
| Symlink to outside repo | Capture leaks external files | Default deny symlinks escaping root; optionally capture symlink metadata only. |
| Existing custom pre-commit hook | Hook conflict | Installer supports fail, wrap with backup, or print script. |
| `--no-verify` bypass | Commit can bypass AgentBrain | Document as workflow limitation; `agentbrain scan` can be run in CI later. |
| Multiple agents/commits concurrently | Race in brain repo or source removal | Brain and project locks serialize capture. |
| Worktrees/submodules | Wrong metadata path | Use Git path resolution; submodules treated as separate projects unless configured. |
| Case-insensitive filesystems | Path collision | Normalize and detect duplicate normalized paths. |
| Windows reserved names/path length | Brain checkout failure | Use path-hash plus sanitized basename artifact filenames. |
| Brain remote push fails | Commit blocked by network | Default local-only; push modes configurable. |
| Old junk exists before hook install | First commit noisy | `agentbrain adopt` cleans baseline first. |
| Review agent over-keeps | Junk becomes durable | Default instruction says uncertainty should capture; human can inspect review receipts. |


## False-green risks

These are implementation outcomes that could appear to work in demos while failing the product intent.

| false green | why it would look successful | why it is wrong | required guard |
| --- | --- | --- | --- |
| Only untracked files are scanned | `notes.md` gets captured in simple demos | `git add .` would bypass cleanup | Include newly staged additions in scanner. |
| `.gitignore` is modified to hide junk | Git status looks clean | Junk remains in the project tree | Never use project ignore mutation as the primary cleanup path. |
| Review receipts are path-persistent forever | Review stops blocking | Future unrelated junk at same path can pass | Scope receipts to current `HEAD` and prune. |
| Capture moves before commit | Demo works when nothing fails | Crash or commit failure loses files | Copy/hash/commit/verify before deletion. |
| Hook has its own deletion logic | Pre-commit demo passes | Manual sweep and hook diverge | Both use one capture transaction. |
| Hard-capture walk scans all ignored files | Finds ignored logs | Crawls build outputs and causes noise/performance problems | Hard-capture-only walk with prune dirs and size caps. |
| Reviewer command gets full sensitive content | Agent can classify well | Secrets may leak to external tools | Deny-first policy and bounded previews by default. |
| Search index is treated as source of truth | Search works initially | Rebuild/portability breaks | Manifests and artifacts are source of truth. |
| Existing hook is overwritten | AgentBrain hook works | Project loses previous validation | Safe wrapping, backup, or print-only install mode. |
| Remote push required by default | Brain is backed up | Network failure blocks routine commits | Local commit is default durability; push opt-in. |

## Validation plan

### Unit tests

`internal/config`

- Loads built-in defaults.
- Merges global + project config correctly.
- Rejects unsupported version.
- Compiles `**` globs consistently across OS path separators.
- Warns on broad review globs without hard-capture conventions.

`internal/classify`

- `HEAD` file always returns `durable_ignore`.
- Newly staged `notes.md` returns capture.
- Newly staged `.ai/docs/new-plan.md` returns review.
- `.ai/docs/auth-debug.md` returns hard capture.
- Deny outranks hard capture.
- Soft capture does not outrank review.
- Default unmatched `src/new.go` returns ignore.

`internal/review`

- Admission receipt passes for same path/current `HEAD`.
- Receipt fails after `HEAD` changes.
- Receipt prunes when file disappears.
- Strict mode enforces content hash.
- Admission mode records hash but does not enforce it.

`internal/capture`

- Copy/hash/commit/remove success path.
- Brain commit failure leaves source file.
- Source mutation during copy aborts.
- Staged captured file is removed from index.
- Recovery handles committed capture with leftover source.

### Integration tests with temporary Git repos

1. Initialize temp project, commit `README.md`, install config.
2. Create `notes.md`, `auth-debug.ts`, `.ai/docs/new-plan.md`, `src/new.go`.
3. Stage all files with `git add .`.
4. Run `agentbrain hook pre-commit`.
5. Assert:
   - `notes.md` and `auth-debug.ts` captured into brain and removed from project/index;
   - `.ai/docs/new-plan.md` blocks as review;
   - `src/new.go` remains staged;
   - brain manifest has original paths and hashes.
6. Run `agentbrain review --keep .ai/docs/new-plan.md`.
7. Run hook again.
8. Assert commit can proceed and `.ai/docs/new-plan.md` becomes durable after commit.
9. Modify `.ai/docs/new-plan.md` after commit and assert no future review.

### Hook installer tests

- Installs into normal `.git/hooks`.
- Honors `core.hooksPath`.
- Refuses existing hook with `fail_if_existing`.
- Wraps existing hook with backup in `wrap_existing` mode.
- Prints script in `print_only` mode.
- `doctor` detects missing binary path.

### Cross-platform tests

- Path normalization with Windows separators.
- Brain artifact filename sanitization for reserved characters and names.
- Case-collision detection.
- Long path handling where supported.
- Symlink behavior on OSes where symlink creation is permitted in tests.

### Manual smoke validation

```bash
agentbrain init
agentbrain doctor
mkdir /tmp/ab-smoke && cd /tmp/ab-smoke
git init
echo '# Smoke' > README.md
git add README.md && git commit -m init
agentbrain init-project
agentbrain install-hook
echo scratch > notes.md
echo code > src-debug.ts
git add .
git commit -m smoke
```

Expected result:

- First commit attempt captures `notes.md` and `src-debug.ts` into brain.
- If no review files remain, the hook leaves the index in its final clean state and allows the commit to proceed.
- Brain repo contains manifest and artifacts.
- Project repo no longer contains captured scratch files.

## Implementation sequence / patch-shape guidance

### Phase 1: CLI skeleton and project detection

- Create Go module and `cmd/agentbrain` entrypoint.
- Add command router or lightweight CLI library.
- Implement platform dirs.
- Implement Git root detection and `HEAD` file listing.
- Implement `doctor` and `scan --json` with no mutation.

Validation gate:

```bash
go test ./...
agentbrain doctor
agentbrain scan --json
```

### Phase 2: Config and classifier

- Implement `.agentbrain.yml` loader.
- Add defaults and validation.
- Implement glob matcher and pure classifier.
- Add unit tests for precedence.

Validation gate:

```bash
go test ./internal/config ./internal/classify
```

### Phase 3: Candidate scanner

- Implement staged additions, untracked files, and constrained hard-capture walk.
- Add temp Git repo integration tests.

Validation gate:

```bash
go test ./internal/gitx ./internal/classify ./internal/app
```

### Phase 4: Brain repo and capture transaction

- Implement brain init.
- Implement project ID/run ID/artifact ID.
- Implement copy/hash/manifest/commit/verify/remove transaction.
- Implement recovery primitives.

Validation gate:

```bash
go test ./internal/brain ./internal/capture
```

### Phase 5: Review receipts

- Implement receipt storage in Git metadata path.
- Implement admission, content, and strict modes.
- Implement `agentbrain review` manual flow and JSON provider interface.
- Auto-stage accepted review files when configured.

Validation gate:

```bash
go test ./internal/review ./internal/hook
```

### Phase 6: Hook installation and pre-commit behavior

- Implement `agentbrain hook pre-commit`.
- Implement install/uninstall/print hook.
- Add existing-hook handling modes.
- Add post-commit receipt pruning.

Validation gate:

```bash
go test ./internal/hook ./internal/app
```

### Phase 7: Search, restore, and index

- Implement manifest scan search.
- Implement text grep over artifacts.
- Implement restore command.
- Add optional rebuildable index.

Validation gate:

```bash
go test ./internal/index ./internal/search
```

### Phase 8: End-to-end hardening

- Run full temp-repo E2E tests.
- Test on macOS, Linux, and Windows with Git installed.
- Test Git worktrees and `core.hooksPath`.
- Test brain repo remote optional push.

Validation gate:

```bash
go test ./...
agentbrain doctor
agentbrain scan
agentbrain sweep --dry-run
```


## Risk priority for implementation planning

| priority | risk | why it is high leverage | first proof |
| --- | --- | --- | --- |
| P0 | Staged-addition bypass | Breaks the central cleanup promise. | Temp repo test where `git add .` still captures `notes.md`. |
| P0 | Capture deletes before durable brain commit | Can lose user/agent work. | Fault-injection test where brain commit fails and source remains. |
| P0 | Review receipt loops or stale approvals | Either blocks forever or admits later junk. | Current-HEAD-scoped receipt tests. |
| P0 | Deny files copied to brain/reviewer | Can preserve or leak secrets. | Deny-overrides-capture tests. |
| P1 | Existing hook integration | Can disrupt established workflows. | Hook installer tests with existing pre-commit. |
| P1 | Ignored conventioned junk remains | Leaves the original pain unsolved in repos with existing ignores. | Hard-capture walk test with ignored `debug-output.log`. |
| P1 | Cross-platform path collision | Brain repo may fail on Windows or case-insensitive systems. | Artifact filename sanitization tests. |
| P2 | Search quality | Brain is less useful if retrieval is weak. | Manifest scan and grep before FTS. |
| P2 | Binary bloat | Brain repo grows quickly with screenshots/traces. | Size cap and binary policy tests. |

## Open questions / decisions needed

1. Default soft-capture extensions: whether `**/*.md` should be a global soft-capture default or only specific names like `notes.md`. The safer default is `notes.md`, `*.txt`, logs, traces, and explicit debug/scratch naming; broad Markdown capture may surprise projects that create legitimate docs outside review globs.
2. Binary artifact policy: screenshots are useful agent memory, but can bloat Git. Default proposed policy is metadata for large binaries, copy for small binaries under a configured cap.
3. Existing-hook wrapping: automatic wrapping is useful, but the safest implementation may start with `print_only` plus explicit `wrap_existing` after tests across real hook setups.
4. Auto-review command format: JSON stdin/stdout is proposed, but the exact command examples should be written once the preferred agent runner is chosen.
5. CI integration: pre-commit is local; a later `agentbrain check` command can enforce the same policy in CI.

These are not blockers for v1 design. They are implementation choices with safe defaults already proposed above.


## User-side validation still required

Because no real user project repo is mounted here, these checks must be run later in an actual project before implementation claims are trusted.

1. Install AgentBrain in a repo with an existing custom pre-commit hook and verify `install-hook --print-only`, `fail_if_existing`, and `wrap_existing` behavior.
2. Verify `git add .` followed by commit captures staged scratch files and leaves source files staged.
3. Verify `.ai/docs/*-debug.md` hard-captures instead of entering review.
4. Verify `.ai/docs/new-plan.md` blocks until review, then becomes durable after commit.
5. Verify accepted review receipts are pruned after commit and do not survive branch switches.
6. Verify an ignored `debug-output.log` is still found by hard-capture convention walk while `node_modules` and build outputs are pruned.
7. Verify brain capture failure leaves project files untouched and blocks commit.
8. Verify capture after brain commit but before source removal can be recovered idempotently.
9. Verify Windows path sanitization by creating artifact names with spaces, colons on Unix, long names, and case variants where the OS allows them.
10. Verify remote push modes against offline and failing remotes.

## Completion audit against project guides and platform constraints

### Required sections present

- Baseline design inventory: present.
- Proposed design decision ledger: present.
- Compression review: present.
- Validation plan: present.
- Implementation sequence: present.
- Environment constraints and repo verification caveats: present.

### Minimum effort workflow audit

- Start time: `2026-05-28T15:22:38Z` (`1779981758`).
- Intermediate elapsed-time checks were recorded during design work.
- Minimum floor met at `2026-05-28T15:37:39Z` (`1779982659`), 901 seconds after start.
- Final validation end time: `2026-05-28T15:38:11Z` (`1779982691`), 933 seconds after start.
- No sleep or idle wait was used by this design process.


### ChatGPT sandbox validation commands run

```bash
test -f /mnt/data/design-agentbrain-system.md
rg -n "Baseline design inventory|Proposed design decision ledger|Compression review" /mnt/data/design-agentbrain-system.md
rg -n "<unresolved-marker-pattern>" /mnt/data/design-agentbrain-system.md || true
find /mnt/data -maxdepth 3 -name .git -type d 2>/dev/null | head
git -C /mnt/data status --short --untracked-files=all 2>/dev/null || true
```

Validation result summary: file exists; required sections are present; unresolved marker scan returned no matches; no mounted user project Git repo was available at `/mnt/data`.

### Repository evidence audit

- No mounted user project repo was verified in the ChatGPT sandbox.
- Git tracked/ignored status for the user's actual projects was not verified.
- The design explicitly requires future validation inside real project repos.

### Design completeness audit

The design covers:

- hook behavior;
- hook installation;
- config parser;
- candidate scanner;
- classifier precedence;
- capture transaction;
- review receipt model;
- review provider interface;
- brain repo layout;
- search/retrieval;
- cross-platform path handling;
- failure modes;
- validation gates;
- implementation sequence.

The design intentionally excludes full filesystem virtualization and whole-repo write interception.
