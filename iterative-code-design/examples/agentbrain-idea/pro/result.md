# Design: AgentBrain system

## Intent and problem statement

AgentBrain is a cross-platform Go CLI that keeps project repositories clean while allowing coding agents to create scratch files freely. It captures likely non-durable agent artifacts into one central, git-backed brain repository, then removes the originals from the project only after durable capture succeeds.

The system is intentionally smaller than a virtual filesystem. AgentBrain does not intercept all writes, shadow the project tree, sandbox the agent, modify `.gitignore`, or decide whether source-code changes are correct. It focuses on the pain point that started this design: agents create markdown notes, logs, debug scripts, screenshots, traces, repro files, and temporary analysis files that should not remain in project repositories, yet should not be lost.

The core product invariant is:

```txt
Agents may create mess.
Repos should not contain or ignore that mess.
The mess becomes durable cross-project memory.
```

The implementation target is a single `agentbrain` Go binary for macOS, Windows, and Linux.

## Parsed request

```xml
<design_goal_request>
  <title>AgentBrain system</title>
  <target_design_doc>/mnt/data/design-agentbrain-system.md</target_design_doc>
  <minimum_effort_floor_minutes>21</minimum_effort_floor_minutes>
  <context>Design the hook, config parser, capture transaction, review receipt, any other needed component, and brain repo layout and build a comprehensive code design doc for this system and its components/tools/scripts/etc based on everything for the AgentBrain system we discussed. Design it as a clean, cross-platform (macOS/windows/linux) go application / binary (CLI).</context>
</design_goal_request>
```

## Scope and non-goals

### In scope

- A Go CLI/binary named `agentbrain`.
- Cross-platform behavior for macOS, Windows, and Linux.
- Repository discovery through Git commands.
- Config loading, validation, merging, and explanation.
- Candidate enumeration from Git status plus targeted filesystem scans.
- Classification of new candidate paths into durable, deny, hard capture, review, admitted review, soft capture, or ignore.
- Pre-commit and post-commit hook commands.
- Hook installation and removal with existing hook preservation.
- Two-phase capture transaction into a central brain Git repository.
- Admission-style review receipts for new durable paths.
- Human review and optional agent-review adapter.
- Brain repository layout, manifests, metadata, and commits.
- Search/retrieval over captured artifacts with a simple V1 lexical index and Git-backed fallback.
- Restore/show/recent/doctor/adopt commands.
- Recovery behavior for interrupted capture and hook flows.
- Test and validation gates for a future implementation.

### Out of scope

- FUSE, OverlayFS, virtual filesystem mounts, or full write interception.
- Container or VM isolation.
- Shadow worktrees as the default runtime.
- Modifying project `.gitignore` as a cleanup mechanism.
- Treating project `.gitignore` as the artifact ownership model.
- Reviewing source-code correctness.
- Preventing changes to files already committed in the project.
- Capturing all ignored build outputs or dependency caches.
- Cloud service design for the brain repo.
- Long-running daemon behavior.
- Provider-specific LLM SDK integration in the core binary.

## Inputs, assumptions, and ChatGPT environment constraints

- The uploaded iterative design template requires elapsed-time checks, baseline design inventory, proposed decision ledger, compression review, validation, and honest reporting of unavailable repo evidence.
- The uploaded earlier scoped AgentBrain context describes the system as a repo-wide junk-capture and durable scratch memory tool, not ShadowFS.
- The current ChatGPT sandbox has uploaded files but no mounted target implementation repository.
- No source/runtime code was edited; only this design artifact and disposable validation probes were created.
- Git policy for a real project cannot be verified from this sandbox because no target repo is mounted.
- The future implementation should be validated against real macOS, Windows, and Linux environments because hook execution and path behavior vary by OS and Git installation.

## Current evidence and inspected files

### Files inspected

- `/mnt/data/Pasted markdown(4).md`: the ChatGPT-compatible iterative code-design workflow template for this request.
- `/mnt/data/Pasted markdown.md`: prior scoped AgentBrain writeup emphasizing no ShadowFS, one brain repo, capture/review/sweep behavior, and two-phase capture.
- `/mnt/data/Pasted markdown(1).md`: earlier version of the design workflow template, useful for continuity with the previous design deliverable.
- `/mnt/data`: probed for `.git`, `AGENTS.md`, `.ai/docs/architecture-and-system-design-style.md`, `.ai/docs/code-style.md`, `.ai/docs/prompt-template-authoring.md`, and existing design docs.

### Repository evidence

No mounted target repository was verified. The command `git status --short --untracked-files=all` under `/mnt/data` returned `fatal: not a git repository`. No project guidance files were found under `/mnt/data`.

### Validation probes run during design

Disposable Git repositories were used to validate Git candidate-enumeration assumptions for:

- committed `HEAD` paths versus staged additions;
- untracked files visible to Git;
- ignored files hidden by normal untracked enumeration;
- unborn `HEAD` repositories;
- partially staged new files;
- worktree files changed during capture planning;
- directory-pruning behavior for targeted scans.

Probe results are summarized in the validation probe notes section. The probes are evidence for this design, not implementation code.

## Glossary

| term | meaning |
| --- | --- |
| Project repo | The user's real Git repository where the coding agent is working. |
| Brain repo | The central Git repository owned by AgentBrain, defaulting to a user-level path such as `~/.agentbrain`. |
| Candidate | A project path that is new or otherwise scan-targeted and may require AgentBrain classification. |
| HEAD durable | A path that exists in the project `HEAD`; AgentBrain treats it as durable and does not manage it. |
| Hard capture | A rule that captures a candidate without review, even if it is inside a review glob. |
| Soft capture | A rule that captures a likely scratch candidate after review and deny rules have had priority. |
| Review | An admission gate asking whether a new path may become durable project material. |
| Admission receipt | Local Git-metadata state allowing a reviewed new path through the next successful commit. |
| Capture transaction | The copy/hash/manifest/brain-commit/verify/cleanup sequence that preserves artifacts before removing originals. |
| Targeted filesystem scan | A filesystem scan limited to configured capture/review globs so ignored logs can be found without sweeping all ignored files. |

## Baseline design inventory

| id | source | decision | location | current assumption | why it matters now | pressure signal |
| --- | --- | --- | --- | --- | --- | --- |
| B1 | conversation | AgentBrain is not ShadowFS and must not rely on virtual filesystem interception. | Prior conversation narrowing from AgentFS/ShadowFS to AgentBrain | Compatibility and distribution matter more than invisible path illusion. | The Go binary should use Git/status scanning, hooks, and explicit capture commands. | If users require full write protection from agents, that should become a separate sandbox/FS product tier. |
| B2 | conversation | One central brain stores non-durable artifacts across all projects. | User requirement: one big brain for all projects | Cross-project memory and search are product goals, not incidental storage. | Brain layout, locking, indexing, and remote behavior must be global but project-labeled. | If compliance boundaries require per-project or per-organization stores, store routing must become configurable. |
| B3 | conversation | Files already committed in project `HEAD` are automatically durable. | User clarification that “tracked” means already committed, not merely staged | Existing project files should not require config keep-lists. | Candidate enumeration must distinguish HEAD membership from index membership. | If a project wants to demote previously committed junk, add a separate `retire` workflow rather than changing default durability. |
| B4 | conversation | Newly staged files are still candidates. | Discussion of `git add .` bypass risk | Staging is not durability. | Hooks must inspect staged additions as well as untracked files. | If Git hook constraints prevent index mutation, hook behavior must block and require explicit sweep before commit. |
| B5 | conversation | Review is admission-based by default, not content-change review. | User correction that change-level review is not desired by default | Review asks whether a path may become durable, not whether exact bytes are approved. | Review receipts should be path-scoped and next-commit-scoped, with hashes recorded only for audit unless strict mode is enabled. | Regulated projects can enable strict hash mode without changing default behavior. |
| B6 | conversation | Hard capture conventions must outrank review globs. | User example: `*-debug.*` files inside review directories should not cause review loops | Intentional scratch conventions should be evacuated automatically. | Classifier precedence must put hard capture before review. | If hard capture catches legitimate durable deliverables, the convention must be narrowed. |
| B7 | conversation | No `.gitignore` sprawl and no `.gitignore`-shaped keep burden. | User objection to gitignore-style durable lists | The product solves “do not leave junk in the repo,” not “hide junk from Git.” | Config must express capture/review policy, not ignore policy. | If users request local ignore integration, it should be optional and never the core cleanup mechanism. |
| B8 | conversation | Commit hooks should clean automatic cases and block unresolved review files. | User desired pre-commit hook flow | Commit is the durable egress boundary. | The Go CLI must expose hook subcommands and actionable agent-facing messages. | If teams avoid hooks, equivalent `scan`/`sweep`/CI commands should reuse the same core engine. |
| B9 | conversation | Accepted review items should become durable after commit and not be reviewed again. | User point: accepted review items get staged and committed | HEAD durability should break the review loop. | Post-commit receipt cleanup and next-commit admission state are required. | If commits fail repeatedly, receipts must survive safely without granting broad stale permissions. |
| B10 | conversation | Capture must be loss-safe and two-phase. | Earlier concern about file change loss between detection and promotion/capture | Losing artifacts is worse than leaving junk behind. | Capture transaction must copy/hash/manifest/commit/verify before deleting originals. | If performance pressure pushes streaming deletion, transaction safety must be re-reviewed. |
| B11 | conversation | Deny/security rules must outrank capture because the brain may be remote-backed. | Prior security discussion | The brain repo could be pushed to a remote; accidental secret capture is dangerous. | Classifier and content scanner need deny-first behavior for new candidates. | If deny false positives are too noisy, rules can be narrowed, but deny precedence remains. |
| B12 | uploaded context | Earlier scoped writeup used `.agentfskeep` examples, but this name risks reviving keep-list thinking. | `/mnt/data/Pasted markdown.md` | A minimal repo config is useful, but the semantics must not become reverse `.gitignore`. | Final design should prefer `.agentbrain.yml` and HEAD durability instead of keep lists. | If users demand a tiny text file, it can be a secondary import format mapped into the same config model. |
| B13 | uploaded context | The iterative design template requires durable design evidence and elapsed-time reporting. | `/mnt/data/Pasted markdown(4).md` | The design doc itself must contain baseline, decisions, compression, validation, and audit evidence. | This document must record process evidence, not just final architecture. | If a future non-ChatGPT workflow runs this, evidence paths and citations may differ. |
| B14 | validation probe | Git-visible untracked enumeration misses ignored artifacts. | Disposable Git repo with `*.log` ignored and `debug-output.log` present | Existing ignore rules can hide exactly the files AgentBrain should evacuate. | Candidate enumeration must union Git status with targeted filesystem scans for configured globs. | If targeted scans are too expensive, prune directories and compile globs rather than removing this input. |
| B19 | validation probe | Naive glob semantics can miss root-level directories for `**/dir/**` patterns. | Targeted scan sketch with `screenshots/failure.png` | Glob behavior must be specified and tested, not assumed from a library. | Defaults and matcher implementation must cover root-level and nested screenshot paths. | If the selected Go glob library treats `**` differently, defaults and tests must be adjusted together. |
| B20 | validation probe | `git commit` may report a generic failure status when a hook exits non-zero. | Hook shim probe with fake `agentbrain` command | AgentBrain exit codes are reliable at the hook command boundary, but callers may only see generic Git failure. | Hook output and JSON mode must carry actionable cause, not just process status. | If target agent runners preserve hook exit codes differently, output remains the stable diagnosis path. |
| B15 | validation probe | Unborn `HEAD` repos have no committed durable set. | Disposable `git init` repo before first commit | New repositories cannot rely on `git ls-tree HEAD`. | The candidate engine must handle empty HEAD by treating no paths as HEAD durable and requiring review/capture normally. | If users initialize AgentBrain before the first project commit, `adopt` guidance should be explicit. |
| B16 | requested implementation target | The implementation should be a clean cross-platform Go binary. | Current user request | Distribution should be one executable with minimal shell dependence. | Architecture should use `os/exec` with argv slices, `filepath` boundaries, and OS-specific hook shims only at edges. | If Go cannot meet hook or indexing needs, those should be isolated behind interfaces before adding dependencies. |
| B17 | conversation | Search/indexing/retrieval are enhancements but part of the brain value. | Earlier enhancement list | Captured files should become useful memory, not just an attic. | V1 should include manifest search and simple lexical search; semantic search remains provider-neutral. | If users need semantic retrieval immediately, embeddings should plug into index interfaces without changing capture. |
| B18 | conversation | Agent behavior should not need to be governed heavily. | User’s repeated preference for freedom plus conventions | The system should clean around agents, not require complex agent instructions. | Hooks, conventions, and review messages should be enough for default workflows. | If agents repeatedly fight the system, UX should add clearer commands, not broad behavioral restrictions. |

## Proposed behavior

### User-facing lifecycle

1. User installs `agentbrain` as a Go binary.
2. User runs `agentbrain init` in a project or globally.
3. User optionally edits `.agentbrain.yml` for review globs and capture conventions.
4. User runs `agentbrain install-hooks` to install chained Git hook shims.
5. Agents work normally in the real project repo.
6. On commit, `agentbrain hook pre-commit` classifies new candidate files.
7. Hard/soft captures are copied into the brain repo and removed from the project after verification.
8. Unresolved review files block the commit with a clear instruction to run human or agent review.
9. Accepted review files are admitted for the next commit and staged if needed.
10. After commit, `agentbrain hook post-commit` removes completed admission receipts.
11. Captured artifacts remain searchable and restorable from the brain repo.

### Classification contract

AgentBrain evaluates candidates, not every project file. The classifier returns one action per candidate.

Precedence:

1. `head_durable`: path exists in project `HEAD`; no action.
2. `deny`: path or high-confidence content rule blocks commit and is not captured.
3. `hard_capture`: conventioned scratch file captured without review.
4. `review_admitted`: admission receipt allows the path through the next commit.
5. `review`: path requires human or agent admission decision.
6. `soft_capture`: likely scratch file captured after deny/review checks.
7. `ignore`: AgentBrain leaves it alone.

This order is intentionally asymmetric. Hard capture outranks review so `docs/auth-debug.md` or `.ai/docs/trace-debug.log` is evacuated. HEAD durability is checked before new-candidate classification so `README.md` and existing docs are not re-reviewed merely because they match `*.md` patterns.

### Default policy shape

AgentBrain ships with built-in defaults. Project config can narrow or extend them.

```yaml
version: 1

project:
  id: auto

head_durable: true

hard_capture:
  globs:
    - "**/*-debug.*"
    - "**/debug-*.*"
    - "**/*-repro.*"
    - "**/repro-*.*"
    - "**/*.log"
    - "**/*.trace"
    - "**/*.out"
    - "**/*screenshot*.*"
    - "screenshots/**"
    - "**/screenshots/**"
    - "**/agent-notes*"
    - "**/scratch/**"

review:
  mode: admission
  receipt_scope: next_commit
  unresolved: block
  globs:
    - ".ai/docs/**/*.md"
    - "docs/**/*.md"
  agent_message: "Run `agentbrain review --agent`, or ask the user which review files should become durable."

soft_capture:
  globs:
    - "**/*.md"
    - "**/*.txt"
    - "**/*.tmp"
    - "**/*.bak"
    - "**/*.dump.json"

security:
  deny_globs:
    - ".env"
    - ".env.*"
    - "**/*.pem"
    - "**/*.key"
    - "**/*secret*"
    - "**/*token*"
  content_scan: block_high_confidence

scan:
  prune_dirs:
    - ".git"
    - "node_modules"
    - ".venv"
    - "vendor"
    - "dist"
    - "build"
    - "target"
    - ".next"
    - ".turbo"

hooks:
  pre_commit:
    enabled: true
    auto_capture: true
    auto_review: false
    block_on_review: true
    fail_open_if_missing: false
  post_commit:
    cleanup_receipts: true

brain:
  root: "~/.agentbrain"
  auto_commit: true
  auto_push: false
  local_only: false

index:
  lexical: true
  semantic: false
```

### Candidate enumeration

The candidate engine unions three sources:

1. Paths already in project `HEAD`, used only to mark durability.
2. Git status inputs: staged additions and Git-visible untracked files.
3. Targeted filesystem hits for configured capture/review globs, including ignored files hidden from normal untracked output.

Git commands, invoked through `exec.CommandContext` without shell interpolation:

```bash
git rev-parse --show-toplevel
git rev-parse --git-common-dir
git rev-parse --verify HEAD
git ls-tree -r -z --name-only HEAD
git diff --cached --name-only --diff-filter=A -z
git ls-files --others --exclude-standard -z
```

When `HEAD` is unborn, the durable set is empty. The command failure is handled as a known state, not a fatal error.

Targeted scans walk the worktree using Go filesystem APIs and compiled glob matchers. They prune configured large directories and never descend into `.git`. A targeted scan may find `debug-output.log` even if `*.log` is ignored by Git.

### Hook behavior

`agentbrain hook pre-commit` is the enforcing path.

Behavior:

1. Resolve project root and Git common dir.
2. Load merged config.
3. Ensure brain repo exists or initialize it when allowed.
4. Enumerate candidates.
5. Classify candidates.
6. Abort on deny findings.
7. Capture automatic candidates through the transaction engine.
8. Remove captured files from index/worktree only after brain commit verification.
9. Stage admitted review files when needed.
10. If unresolved review remains, block commit with an agent-actionable message.
11. If hook mutated the index, exit with a retry-required code by default so the next commit attempt uses a stable index.
12. If no blockers remain, allow commit.

The retry-after-mutation default avoids surprising commits where the hook removed staged junk and the commit silently proceeds with a changed index. Users can opt into `continue_after_auto_capture: true` later, but V1 should prefer explicit safety.

`agentbrain hook post-commit`:

1. Load project-local receipts.
2. Check which admitted paths now exist in `HEAD`.
3. Remove completed admission receipts.
4. Preserve receipts for paths not committed yet.
5. Clean stale cleanup receipts only after verifying project and brain state.

### Review behavior

Review is admission-based by default. It answers:

```txt
Should this new path be allowed to become durable project material?
```

It does not ask whether exact current bytes are approved unless `review.mode: strict_content` is configured.

Review actions:

- `keep`: write an admission receipt and optionally stage the path.
- `capture`: run capture transaction and remove the project copy after verification.
- `delete`: remove after explicit confirmation or explicit agent-review decision.
- `skip`: leave unresolved and keep blocking commit.
- `open` / `show`: inspect content without decision.

Receipts are branch-scoped, path-scoped, and next-successful-commit scoped. They record hashes for audit but do not enforce hashes in default admission mode.

### Brain repository behavior

The brain repo is a normal Git repository controlled by AgentBrain. It is separate from every project repo.

Default data location:

- macOS/Linux: `~/.agentbrain` unless configured.
- Windows: `%USERPROFILE%\.agentbrain` unless configured.

A future OS-native data-dir mode can use platform app-data locations, but V1 should honor the simple user-visible path because it matches the product mental model and is easy to back up.

Every capture creates a manifest and commit. Brain commits are automated, deterministic, and project-labeled.

Example commit message:

```txt
capture(my-app): 4 artifacts from feature/auth-cleanup

Project: my-app
Project HEAD: a1b2c3d4
Capture: 20260528T155426Z-7f3a9c
Files: 4
```

## Architecture overview

AgentBrain is a layered Go CLI. Shell/Git/platform details live at the edges. Core classification and transactions are deterministic Go packages that can be unit-tested without real Git when using fakes.

```txt
cmd/agentbrain
  parses CLI and exits with mapped codes

internal/app
  coordinates command use cases

internal/config
  loads, merges, validates, explains config

internal/gitexec
  invokes Git CLI safely and parses NUL output

internal/project
  resolves repo root, Git common dir, branch, HEAD, project id

internal/candidate
  enumerates HEAD durable paths, staged additions, untracked paths, targeted scan hits

internal/rules
  compiles globs and path/content rule sets

internal/classify
  pure classifier from candidate + policy + receipts to action

internal/capture
  plans and executes two-phase capture transactions

internal/brain
  owns brain repo layout, project metadata, commits, and remote policy

internal/receipt
  stores admission and cleanup receipts under the project Git common dir

internal/hook
  installs/removes/chains hook shims and implements hook subcommands

internal/review
  interactive review and agent-review adapter

internal/index
  rebuildable lexical index and manifest search

internal/security
  deny path rules and high-confidence content scanning

internal/platform
  OS-specific path, executable, file locking, and hook-script details

internal/output
  table, JSON, and agent-message renderers
```

Data flow:

```txt
CLI command
  -> app use case
    -> project resolver
    -> config loader
    -> candidate enumerator
    -> classifier
    -> capture/review/hook action
      -> brain repo + project Git common dir state
      -> output renderer
```

## Core Go interfaces

The implementation should keep use-case orchestration separate from side-effecting adapters. Interfaces below are owned by the domain-facing packages that consume them; concrete implementations live in Git, filesystem, brain, and platform packages.

```go
type ProjectGit interface {
    Root(ctx context.Context) (ProjectRoot, error)
    CommonDir(ctx context.Context) (string, error)
    Head(ctx context.Context) (HeadRef, error)
    HeadPaths(ctx context.Context) (PathSet, error)
    StagedAdditions(ctx context.Context) ([]GitPath, error)
    Untracked(ctx context.Context) ([]GitPath, error)
    RemoveFromIndex(ctx context.Context, paths []GitPath) error
    AddToIndex(ctx context.Context, paths []GitPath) error
}

type CandidateEnumerator interface {
    Enumerate(ctx context.Context, project ProjectSnapshot, cfg CompiledConfig) ([]Candidate, error)
}

type Classifier interface {
    Classify(ctx context.Context, candidates []Candidate, policy Policy, receipts ReceiptView) ([]Classification, error)
}

type CaptureStore interface {
    Capture(ctx context.Context, plan CapturePlan) (CaptureResult, error)
}

type ReceiptStore interface {
    LoadAdmissions(ctx context.Context, project ProjectSnapshot) (AdmissionSet, error)
    SaveAdmission(ctx context.Context, admission AdmissionDecision) error
    CompleteCommittedAdmissions(ctx context.Context, head PathSet) (ReceiptCleanupResult, error)
}
```

Interface boundaries are intentionally narrow. For example, the classifier should not know how Git commands are invoked, and the hook package should not know how files are copied into the brain. This makes it possible to test the classifier with pure fixtures, the capture transaction with fake stores, and the Git adapter with disposable repositories.

## Go package and file ownership

```txt
cmd/agentbrain/main.go
internal/app/app.go
internal/app/scan.go
internal/app/sweep.go
internal/app/review.go
internal/app/hook.go
internal/app/search.go
internal/app/restore.go
internal/config/config.go
internal/config/defaults.go
internal/config/load.go
internal/config/schema.go
internal/config/explain.go
internal/gitexec/git.go
internal/gitexec/status.go
internal/gitexec/index.go
internal/gitexec/tree.go
internal/project/project.go
internal/project/identity.go
internal/project/state.go
internal/candidate/enumerate.go
internal/candidate/head.go
internal/candidate/git_inputs.go
internal/candidate/targeted_scan.go
internal/candidate/types.go
internal/rules/glob.go
internal/rules/compile.go
internal/rules/match.go
internal/rules/doublestar.go
internal/classify/classifier.go
internal/classify/actions.go
internal/classify/explain.go
internal/capture/plan.go
internal/capture/transaction.go
internal/capture/staging.go
internal/capture/manifest.go
internal/capture/cleanup.go
internal/capture/recovery.go
internal/brain/layout.go
internal/brain/repo.go
internal/brain/commit.go
internal/brain/remote.go
internal/receipt/store.go
internal/receipt/admission.go
internal/receipt/cleanup.go
internal/hook/install.go
internal/hook/shim.go
internal/hook/precommit.go
internal/hook/postcommit.go
internal/review/interactive.go
internal/review/agent.go
internal/review/schema.go
internal/index/index.go
internal/index/jsonl.go
internal/index/lexical.go
internal/index/query.go
internal/security/deny.go
internal/security/content.go
internal/security/redact.go
internal/platform/paths.go
internal/platform/lock.go
internal/platform/atomic.go
internal/platform/hooks.go
internal/output/human.go
internal/output/json.go
internal/output/errors.go
internal/diag/log.go
internal/diag/events.go
internal/testutil/git_repo.go
internal/testutil/files.go
```

Import direction:

```txt
cmd/agentbrain
  -> internal/app
    -> internal/config, internal/project, internal/candidate, internal/classify,
       internal/capture, internal/review, internal/index, internal/output

internal/capture
  -> internal/brain, internal/gitexec, internal/platform, internal/security

internal/classify
  -> internal/rules, internal/security, internal/receipt types only
```

Forbidden imports:

- Core packages must not import `cmd/agentbrain`.
- `internal/classify` must not import `internal/gitexec`, `internal/brain`, or `internal/platform`.
- `internal/config` must not import command packages.
- `internal/index` must not be imported by `internal/capture`.

Ownership rules:

- `cmd/agentbrain` contains no domain logic.
- `internal/app` composes services but does not implement low-level Git or filesystem mechanics.
- `internal/classify` is pure and table-testable.
- `internal/capture` owns all file deletion decisions.
- `internal/brain` owns the brain repo layout and Git commit behavior.
- `internal/receipt` owns local project Git metadata state.
- `internal/hook` owns Git hook installation and hook-specific exit behavior.
- `internal/platform` is the only package with OS-specific branches.
- No package named `manager` should be introduced.

## Config parser design

### Config sources and precedence

From lowest to highest precedence:

1. Built-in defaults.
2. Global config: `$AGENTBRAIN_CONFIG` when set, otherwise `~/.agentbrain/config.yml`.
3. Project config: `<project-root>/.agentbrain.yml`.
4. CLI flags.

`agentbrain config explain` prints the merged config with source annotations.

### Parser responsibilities

- Expand `~` and environment variables only in fields explicitly marked as paths.
- Normalize all project-relative patterns to slash-separated Git-style paths.
- Reject absolute globs in project capture/review rules.
- Reject globs containing `..` path escapes.
- Compile globs once during load.
- Validate that hard/soft/review rules are not empty after merge.
- Validate enum fields such as review mode, unresolved behavior, and content scan mode.
- Detect submodule roots when possible and add them to scan prune boundaries by default.
- Define and test `**` semantics explicitly. Root-level directories such as `screenshots/failure.png` must match either `screenshots/**` or a glob library that treats `**/screenshots/**` as including root-level directories.
- Preserve unknown keys as warnings by default; `--strict-config` makes them errors.

### Go types

```go
type Config struct {
    Version     int            `yaml:"version"`
    Project     ProjectConfig  `yaml:"project"`
    HeadDurable bool           `yaml:"head_durable"`
    HardCapture RuleSetConfig  `yaml:"hard_capture"`
    Review      ReviewConfig   `yaml:"review"`
    SoftCapture RuleSetConfig  `yaml:"soft_capture"`
    Security    SecurityConfig `yaml:"security"`
    Scan        ScanConfig     `yaml:"scan"`
    Hooks       HooksConfig    `yaml:"hooks"`
    Brain       BrainConfig    `yaml:"brain"`
    Index       IndexConfig    `yaml:"index"`
    Limits      LimitsConfig   `yaml:"limits"`
}

type RuleSetConfig struct {
    Globs []string `yaml:"globs"`
}

type ReviewConfig struct {
    Mode         ReviewMode `yaml:"mode"`
    ReceiptScope string     `yaml:"receipt_scope"`
    Unresolved   string     `yaml:"unresolved"`
    Globs        []string   `yaml:"globs"`
    AgentMessage string     `yaml:"agent_message"`
}

type BrainConfig struct {
    Root       string `yaml:"root"`
    AutoCommit bool  `yaml:"auto_commit"`
    AutoPush   bool  `yaml:"auto_push"`
    LocalOnly  bool  `yaml:"local_only"`
}

type LimitsConfig struct {
    MaxCaptureFileMB int    `yaml:"max_capture_file_mb"`
    MaxReviewPreviewKB int  `yaml:"max_review_preview_kb"`
    MaxContentScanKB int    `yaml:"max_content_scan_kb"`
    MaxHookScanMS int       `yaml:"max_hook_scan_ms"`
    OnLargeCapture string   `yaml:"on_large_capture"`
}
```

YAML support requires one external dependency. The preferred dependency should be isolated inside `internal/config` so a future TOML/JSON parser swap does not affect domain packages. The binary remains a single compiled executable.

### `config explain` output

`agentbrain config explain` should show the merged policy and source of each section so users can debug surprising classifications without reading implementation code.

Example:

```txt
AgentBrain config for my-app

brain.root
  value: ~/.agentbrain
  source: built-in default

review.globs
  value:
    - .ai/docs/**/*.md
    - docs/**/*.md
  source: .agentbrain.yml

hard_capture.globs[0]
  value: **/*-debug.*
  source: built-in default
```

JSON mode should include the same values with `source` metadata per field.

### Config examples

Minimal project config for a repo that only wants review under durable doc directories:

```yaml
version: 1
review:
  globs:
    - ".ai/docs/**/*.md"
    - "docs/**/*.md"
```

Config for a repo where agents are instructed to create debug scripts with a suffix:

```yaml
version: 1
hard_capture:
  globs:
    - "**/*-debug.*"
    - "**/*-repro.*"
review:
  globs:
    - ".ai/docs/**/*.md"
```

Config for a stricter repo that wants exact content review for new docs:

```yaml
version: 1
review:
  mode: strict_content
  globs:
    - "docs/**/*.md"
```

Config import/migration note: if a user later wants `.agentfskeep` compatibility, implement it as a migration/import command that writes `.agentbrain.yml`. Do not make keep files part of the main runtime path.

## Candidate and classifier design

### Candidate model

```go
type CandidateSource string

const (
    SourceStagedAddition CandidateSource = "staged_addition"
    SourceUntrackedGit   CandidateSource = "untracked_git"
    SourceTargetedScan   CandidateSource = "targeted_scan"
)

type Candidate struct {
    Path            string
    AbsPath         string
    Sources         []CandidateSource
    ExistsInHEAD    bool
    IsStagedAdd     bool
    IsWorktreeFile  bool
    IsSymlink       bool
    SizeBytes       int64
    WorktreeHash    string
    IndexHash       string
}
```

Candidate paths are always stored as slash-separated paths relative to the project root. `AbsPath` exists only at filesystem boundaries and is not serialized into brain manifests unless explicitly configured for local audit.

### Classification model

```go
type Action string

const (
    ActionHeadDurable   Action = "head_durable"
    ActionDeny          Action = "deny"
    ActionHardCapture   Action = "hard_capture"
    ActionReviewAdmit   Action = "review_admitted"
    ActionReview        Action = "review"
    ActionSoftCapture   Action = "soft_capture"
    ActionIgnore        Action = "ignore"
)

type Classification struct {
    Candidate Candidate
    Action    Action
    RuleID    string
    Reason    string
    Severity  string
}
```

The classifier has no side effects. It receives compiled rules, candidate facts, security findings, and admission receipt state, then returns a classification.

## Capture transaction design

### Transaction goals

- Never delete a project file before the brain copy is verified.
- Preserve both staged and worktree variants when they differ.
- Make recovery possible after crashes or partial failures.
- Keep project Git and brain Git separate.
- Avoid shell quoting bugs by using argv-based Git invocation.

### Capture stages

1. Acquire project lock under `<git-common-dir>/agentbrain/locks/project.lock`.
2. Acquire brain lock under `<brain-root>/.agentbrain-lock` or OS-specific lock file.
3. Re-enumerate candidate facts for paths in the capture plan.
4. Create brain staging directory under `<brain-root>/.agentbrain-tmp/staging/<capture-id>`.
5. Copy each source variant to staging.
6. Hash original and staged bytes.
7. Abort if a source changed while copying.
8. Write `manifest.json` in staging.
9. Move staging into final brain path using atomic same-filesystem rename when possible.
10. `git add` final brain paths.
11. `git commit` the brain repo.
12. Verify committed tree contains manifest and expected artifacts.
13. Remove captured staged additions from project index.
14. Remove captured worktree files.
15. Write cleanup receipt and then mark it completed.
16. Release locks.

### Manifest model

```go
type CaptureManifest struct {
    SchemaVersion int             `json:"schema_version"`
    CaptureID     string          `json:"capture_id"`
    CreatedAt     time.Time       `json:"created_at"`
    Project       ProjectSnapshot `json:"project"`
    Rules         []RuleHit       `json:"rules"`
    Files         []CapturedFile  `json:"files"`
    Git           BrainGitRecord  `json:"git"`
}

type CapturedFile struct {
    OriginalPath string        `json:"original_path"`
    BrainPath    string        `json:"brain_path"`
    Variants     []FileVariant `json:"variants"`
    Action       Action        `json:"action"`
    Reason       string        `json:"reason"`
}

type FileVariant struct {
    Kind       string `json:"kind"` // worktree, index, symlink
    SizeBytes  int64  `json:"size_bytes"`
    SHA256     string `json:"sha256"`
    Mode       string `json:"mode"`
}
```

### Cleanup semantics

- If a file is staged as a new addition, remove it from the index with `git rm --cached --force -- <path>` after brain verification.
- If a worktree file exists and was captured, remove it with Go filesystem APIs after verifying it still matches the captured hash.
- If the worktree file changed after capture, leave it in place and report a retry-needed cleanup warning.
- If cleanup fails after brain commit, `agentbrain doctor` can retry because the manifest and cleanup receipt remain.

## Review receipt design

Receipts live under the project Git common dir, not the worktree:

```txt
<git-common-dir>/agentbrain/
  admissions/
    <branch-id>.json
  cleanup/
    <capture-id>.json
  locks/
```

Admission receipt:

```json
{
  "schema_version": 1,
  "repo_root_hash": "sha256:...",
  "branch": "feature/auth-docs",
  "base_head": "a1b2c3d4",
  "scope": "next_successful_commit",
  "mode": "admission",
  "decisions": [
    {
      "path": ".ai/docs/new-auth-plan.md",
      "decision": "keep",
      "initial_sha256": "abc123",
      "enforce_sha256": false,
      "accepted_by": "agent-review",
      "created_at": "2026-05-28T15:54:26Z"
    }
  ]
}
```

Receipt rules:

- Default admission receipts are path-based and next-commit-scoped.
- Content hashes are recorded for audit but not enforced by default.
- Strict mode can enforce hashes per project.
- Receipts are branch-scoped.
- Receipts survive failed commit attempts.
- Post-commit removes a receipt only after the admitted path exists in the new `HEAD`.
- If a path disappears before commit, the receipt can be pruned by `doctor`.

## Agent review adapter schema

The core binary should not import an LLM/provider SDK. `review --agent` invokes a configured command with JSON on stdin and expects JSON on stdout.

Input:

```json
{
  "schema_version": 1,
  "project": {
    "id": "my-app",
    "branch": "feature/auth-docs",
    "head": "a1b2c3d4"
  },
  "policy": {
    "default_when_uncertain": "capture",
    "review_mode": "admission"
  },
  "candidates": [
    {
      "path": ".ai/docs/new-auth-plan.md",
      "matched_rule": "review:.ai/docs/**/*.md",
      "size_bytes": 1420,
      "summary": "Markdown document describing auth cleanup plan",
      "preview": "# Auth cleanup plan\n..."
    }
  ]
}
```

Output:

```json
{
  "schema_version": 1,
  "decisions": [
    {
      "path": ".ai/docs/new-auth-plan.md",
      "decision": "keep",
      "reason": "Durable architecture note intended for version control"
    }
  ]
}
```

Valid decisions are `keep`, `capture`, `delete`, and `skip`. Invalid paths, missing decisions, duplicate paths, or decisions for non-review candidates are rejected. `delete` requires either interactive confirmation or config enabling agent deletion.

## Brain repo layout

```txt
~/.agentbrain/
  .git/
  config.yml
  projects/
    <project-id>/
      project.json
      captures/
        2026/
          05/
            28/
              <capture-id>/
                manifest.json
                files/
                  notes.md
                  auth-debug.ts
                  debug-output.log
                summaries/
                  summary.md
  index/
    files.jsonl
    captures.jsonl
    projects.jsonl
  .agentbrain-local/
    locks/
    staging/
    index.db
    recovery/
```

Committed to brain Git:

- project metadata;
- capture manifests;
- captured artifacts;
- small summaries;
- rebuildable JSONL indexes when enabled.

Not committed by default:

- locks;
- staging directories;
- local index database;
- recovery scratch state;
- provider-specific embedding caches.

`project-id` is derived from config when present; otherwise from Git remote URL plus normalized repo root name. The derived value should be stable but not leak full local paths into the brain repo by default.

### Project identity derivation

Priority:

1. `project.id` in `.agentbrain.yml`.
2. Hash of primary Git remote URL plus display name from repo directory.
3. Hash of absolute repo root plus display name when no remote exists.

Stored `project.json`:

```json
{
  "schema_version": 1,
  "project_id": "my-app",
  "display_name": "my-app",
  "identity_kind": "git_remote_hash",
  "remote_hash": "sha256:...",
  "first_seen_at": "2026-05-28T15:54:26Z"
}
```

The committed brain metadata should avoid raw local paths by default. Local path mappings can live in `.agentbrain-local` if needed for restore convenience.

## Hook installation design

Git hook files are scripts, even on many Windows Git installations. AgentBrain should install minimal shims that call the Go binary.

Design goals:

- Do not overwrite existing hooks.
- Preserve existing behavior through chaining.
- Avoid symlinks because Windows support varies.
- Avoid shell-specific heavy logic.
- Make uninstall safe.

Installation steps:

1. Resolve Git common dir.
2. Detect existing `pre-commit` and `post-commit` hook files.
3. If an existing hook is not AgentBrain-managed, move it to `<git-common-dir>/hooks/agentbrain-chain/<hook-name>.user` or wrap it in place with a marked block.
4. Write a shim with an AgentBrain marker.
5. Store hook install metadata under `<git-common-dir>/agentbrain/hook-install.json`.
6. Verify the binary path is executable.
7. Print the exact commands the hook will run.

Preferred hook shim shape:

```sh
#!/bin/sh
# agentbrain hook shim v1
agentbrain hook pre-commit
status=$?
if [ $status -ne 0 ]; then
  exit $status
fi
if [ -x "$(git rev-parse --git-common-dir)/hooks/agentbrain-chain/pre-commit.user" ]; then
  "$(git rev-parse --git-common-dir)/hooks/agentbrain-chain/pre-commit.user"
fi
```

On Windows, the binary is still invoked as `agentbrain.exe` when discovered during install, but the hook shim remains POSIX shell compatible for Git for Windows. A future native hook launcher can be added under `internal/platform/hooks_windows.go` if real-world validation shows Git environments that do not run shell hooks.

## Build, dependency, and release design

### Go module policy

- Target Go version should be declared in `go.mod` and tested in CI.
- Keep dependencies small and isolated:
  - YAML parser only inside `internal/config`.
  - Doublestar glob matcher only inside `internal/rules` if a dependency is chosen.
  - Optional index database dependency only inside `internal/index`.
- Domain packages should not import CLI, platform hook, or provider packages.
- All external command execution must go through `internal/gitexec` or a narrow command adapter.

Suggested dependency posture:

| need | preferred shape |
| --- | --- |
| YAML | one YAML package isolated in `internal/config` |
| doublestar globbing | one glob package isolated in `internal/rules`, or a small custom matcher with tests |
| terminal prompts | standard input/output first; optional prompt helper isolated in `internal/review` |
| lexical index | start with JSONL and pure-Go scanning; add an embedded DB only after profiling |
| semantic search | provider-neutral external command or plugin later, not V1 core |

### Binary release shape

Release artifacts:

```txt
agentbrain_darwin_amd64
agentbrain_darwin_arm64
agentbrain_linux_amd64
agentbrain_linux_arm64
agentbrain_windows_amd64.exe
agentbrain_windows_arm64.exe
checksums.txt
```

The binary should be relocatable. Hook install records either the absolute binary path or a PATH-based invocation according to config. `agentbrain doctor` should report when installed hooks point to a missing binary.

### CI matrix

- `go test ./...` on Linux, macOS, and Windows.
- Integration tests requiring Git installed.
- Hook tests on Git for Windows.
- Race tests for lock/capture packages on supported platforms where practical.
- Golden JSON output tests for `scan --json`, `review --json`, and hook errors.

## CLI commands

```txt
agentbrain init
agentbrain config explain
agentbrain install-hooks
agentbrain uninstall-hooks
agentbrain scan [--json]
agentbrain sweep [--apply] [--json]
agentbrain review [--agent] [--json]
agentbrain hook pre-commit
agentbrain hook post-commit
agentbrain run -- <agent-command>
agentbrain search <query>
agentbrain grep <pattern>
agentbrain recent [--project <id>]
agentbrain show <capture-id>
agentbrain restore <capture-id> [--path <path>]
agentbrain adopt
agentbrain doctor
agentbrain brain status
agentbrain brain push
```

### Command acceptance criteria

| command | acceptance criteria |
| --- | --- |
| `scan` | Reports the same classifications as hook pre-commit without mutating project or brain state. |
| `sweep --apply` | Captures automatic candidates, leaves review candidates, and never deletes before verified brain commit. |
| `review` | Writes admission receipts or captures selected files through the transaction engine. |
| `hook pre-commit` | Blocks deny/review, captures automatic candidates, and exits retry-required after mutation. |
| `hook post-commit` | Cleans only receipts completed by the new HEAD. |
| `doctor` | Reports and repairs only states it can verify from receipts/manifests. |
| `restore` | Copies from brain to project without removing brain history and without overwriting unless forced. |

### UX message contracts

Human output should be compact and action-oriented. JSON output should be stable and complete enough for agents.

Pre-commit review block:

```txt
AgentBrain blocked this commit: review required.

Review candidates:
  .ai/docs/new-auth-plan.md
    matched review glob .ai/docs/**/*.md

Next actions:
  agentbrain review
  agentbrain review --agent
```

Pre-commit auto-capture retry:

```txt
AgentBrain captured 3 scratch artifacts into the brain repo and updated the index/worktree.

Captured:
  notes.md -> capture 20260528T155426Z-7f3a9c
  auth-debug.ts -> capture 20260528T155426Z-7f3a9c
  debug-output.log -> capture 20260528T155426Z-7f3a9c

Please re-run your commit so Git uses the cleaned state.
```

Security block:

```txt
AgentBrain blocked this commit: deny rule matched.

Blocked:
  .env.local
    matched security deny glob .env.*

This file was not copied to the brain repo.
```

### Exit codes

| code | meaning |
| --- | --- |
| 0 | success / clean / allowed to proceed |
| 1 | unexpected internal error |
| 2 | review required |
| 3 | deny/security block |
| 4 | capture failed and project files were left untouched |
| 5 | config error |
| 6 | brain repo unavailable or locked |
| 7 | hook mutation occurred; retry commit with updated index/worktree |

Machine-readable commands support `--json` and output stable fields: `path`, `sources`, `classification`, `matched_rule`, `reason`, `suggested_command`, `capture_id`, and `blocked_reasons`.

Example `scan --json`:

```json
{
  "schema_version": 1,
  "project_id": "my-app",
  "head": "a1b2c3d4",
  "candidates": [
    {
      "path": "notes.md",
      "classification": "soft_capture",
      "matched_rule": "soft_capture:**/*.md",
      "suggested_command": "agentbrain sweep --apply"
    },
    {
      "path": ".ai/docs/new-plan.md",
      "classification": "review",
      "matched_rule": "review:.ai/docs/**/*.md",
      "suggested_command": "agentbrain review"
    }
  ],
  "blocked_reasons": []
}
```

The exit codes above are AgentBrain process codes. A surrounding `git commit` process may collapse hook failures into a generic Git failure status. Agents should inspect AgentBrain hook output, not rely only on the final `git commit` process code.

## Adopt command behavior

`agentbrain adopt` is the safe first-run command for repositories that already contain untracked scratch artifacts. It runs the normal classifier and capture transaction, but presents the results as onboarding rather than hook enforcement.

Modes:

```txt
agentbrain adopt --dry-run
agentbrain adopt --apply
agentbrain adopt --review
agentbrain adopt --agent-review
```

Adopt rules:

- Existing committed files remain HEAD durable.
- Existing untracked files matching hard/soft capture can be captured.
- Existing review files require review unless `--agent-review` is configured.
- Denied files block and are not copied.
- After successful adopt, installing hooks should not immediately trip on old junk.
- Adopt writes a local baseline receipt under the Git common dir so `doctor` can distinguish first-run cleanup from normal hook cleanup.

## Restore/show/recent behavior

Captured artifacts are not deleted from the brain when restored. Restore creates a new project worktree file and therefore that restored path is again subject to normal AgentBrain rules until it is committed or admitted.

Commands:

```txt
agentbrain recent --project my-app
agentbrain show <capture-id>
agentbrain show <capture-id> --path notes.md
agentbrain restore <capture-id> --path notes.md
agentbrain restore <capture-id> --path notes.md --to .ai/docs/recovered-note.md
```

Restore safety rules:

- Refuse to overwrite an existing worktree file unless `--force` is provided.
- If restoring into a review glob, print that the restored file will need review before commit.
- If restoring a denied path such as `.env.local`, block by default.
- Preserve original file mode where safe, but do not restore executable bits for scripts unless config allows it.
- Record restore events in local project Git common dir for audit, not in the worktree.

## Search and indexing design

V1 search should be useful without making capture correctness depend on indexing.

Layers:

1. Manifest scan: read committed manifests and filter by project, action, path, time, and extension.
2. Lexical file search: pure-Go scanner over captured text-like files with size limits.
3. JSONL index: rebuildable committed metadata for `files`, `captures`, and `projects`.
4. Local index database: optional non-committed cache under `.agentbrain-local/index.db`.
5. Semantic index: future provider-neutral interface, off by default.

The indexer consumes brain manifests after capture. If indexing fails, capture remains successful and search reports stale-index warnings.

## Performance and size limits

AgentBrain runs on the commit path, so default behavior must be bounded.

Limits:

- Targeted scans prune large dependency/build directories by default.
- Content scanning reads only up to a configured byte limit for most files.
- Large binary files matching capture rules require size policy handling.
- Brain commits batch all files from one sweep/hook run into one commit.
- Index rebuilds should not run synchronously in pre-commit unless tiny.
- Hook commands should print timing diagnostics under `--debug` to identify slow globs.

Suggested defaults:

```yaml
limits:
  max_capture_file_mb: 50
  max_review_preview_kb: 32
  max_content_scan_kb: 512
  max_hook_scan_ms: 3000
  on_large_capture: block
```

If a large artifact is blocked, the message should offer `agentbrain sweep --apply --allow-large <path>` rather than silently skipping it.

## Observability and diagnostics

AgentBrain should be quiet during successful hooks and verbose when action is required. Diagnostics must help both humans and agents understand what happened without exposing sensitive content.

Diagnostic surfaces:

- Human tables for interactive commands.
- Stable JSON for agents and wrappers.
- `agentbrain doctor` for state repair.
- `agentbrain brain status` for brain repo health.
- Debug logs only when `AGENTBRAIN_LOG` or `--debug` is set.

Suggested debug log fields:

```json
{
  "time": "2026-05-28T15:54:26Z",
  "command": "hook pre-commit",
  "project_id": "my-app",
  "capture_id": "20260528T155426Z-7f3a9c",
  "event": "capture_verified",
  "paths": 3
}
```

Logs should not include file contents. Path redaction should be configurable for users who do not want local repo names in logs.

## Threat model and privacy boundaries

AgentBrain is not a secret scanner or DLP product, but it must avoid making secret exposure worse.

Threats considered:

- Agent writes a `.env.local` or key file and attempts to commit.
- Agent writes logs containing high-confidence credentials.
- Brain repo is later pushed to a remote.
- Captured manifests leak local machine paths.
- Agent review adapter receives more file content than necessary.
- Hook shims are left pointing to stale binaries.

Mitigations:

- Deny path rules and high-confidence content blocks outrank capture.
- Brain auto-push is disabled by default.
- Manifests store project-relative paths and hashed identity by default.
- Agent review input includes previews and summaries with size limits, not unlimited file dumps.
- `doctor` validates hook binary paths and reports stale installs.
- Config can mark projects as `local_only` to disable remote push commands for that project.

## Security design

Security decisions:

- Deny rules only apply to new candidates; AgentBrain does not police existing committed files.
- Deny outranks hard capture and soft capture.
- High-confidence content findings block capture by default.
- Denied files are not copied into the brain repo.
- Output redacts suspicious values in human and JSON messages.
- Brain remote push is explicit by default; hooks do not push automatically.

High-confidence content examples:

- PEM private key blocks.
- Common cloud credential formats when matched with high confidence.
- `.env` style files matched by path deny rules.

Ambiguous words such as `token` in source filenames may be noisy. Projects can override deny globs, but deny precedence remains.

## Proposed design decision ledger

| id | decision | location | reason | assumption | related baseline ids |
| --- | --- | --- | --- | --- | --- |
| D1 | Build AgentBrain as a Go CLI/binary using Git/status scanning and hooks, not a filesystem layer. | `cmd/agentbrain`, `internal/app`, `internal/hook` | Solves repo pollution with far less compatibility risk than ShadowFS. | Commit-time and sweep-time cleanup are sufficient for the stated pain. | B1, B16 |
| D2 | Use system Git CLI via argv-based `exec.CommandContext` instead of embedding Git implementation in core. | `internal/gitexec` | Git CLI preserves exact project semantics and avoids reimplementing index behavior. | Git is installed in target developer environments. | B3, B4, B16 |
| D3 | Treat project `HEAD` membership as the durability source. | `internal/candidate/head.go` | Removes manual durable keep lists and matches user intent. | Existing committed paths are project-owned. | B3, B7 |
| D4 | Include staged additions and Git-visible untracked files as candidates. | `internal/candidate/git_inputs.go` | Prevents `git add .` bypass. | New index entries are not durable until committed. | B4 |
| D5 | Add targeted filesystem scans for configured globs. | `internal/candidate/targeted_scan.go` | Captures ignored logs/traces/screenshots without scanning all ignored files. | Configured globs and prune dirs keep scans bounded. | B14 |
| D6 | Keep classifier pure and precedence-driven. | `internal/classify` | Avoids scattered conditionals across scan, sweep, hook, and review commands. | Candidate facts and compiled config are enough to classify. | B3, B4, B6, B8 |
| D7 | Put deny/security before capture. | `internal/security`, `internal/classify` | Prevents remote-capable brain from preserving secrets. | False positives are safer than accidental secret capture. | B11 |
| D8 | Use admission review receipts by default, not content-hash enforcement. | `internal/receipt/admission.go`, `internal/review` | Avoids change-level review churn. | Review decides whether a path may become durable. | B5, B9 |
| D9 | Store receipts under project Git common dir, never the worktree. | `internal/receipt/store.go` | Avoids creating files that AgentBrain itself must clean. | Git common dir is available for real project repos. | B7, B8, B9 |
| D10 | Make capture a two-phase transaction with brain commit verification before cleanup. | `internal/capture/transaction.go` | Prevents loss between capture and cleanup. | Local brain commit is the durability threshold. | B10 |
| D11 | Capture both index and worktree variants when a new staged file has unstaged differences. | `internal/capture/manifest.go` | Avoids losing partial-stage content. | Extra variants are acceptable in scratch memory. | B4, B10 |
| D12 | Make pre-commit auto-capture then exit retry-required if it mutates index/worktree. | `internal/hook/precommit.go` | Prevents silent commits with changed content after hook mutation. | A second commit attempt is acceptable UX for safety. | B8, B10 |
| D13 | Make post-commit the lifecycle boundary for receipt cleanup. | `internal/hook/postcommit.go` | HEAD durability only exists after successful commit. | Post-commit can inspect new HEAD. | B3, B9 |
| D14 | Use `.agentbrain.yml` as the project config name. | `internal/config/load.go` | Avoids `.agentfskeep`/reverse-ignore framing and supports structured config. | YAML dependency is acceptable inside config package. | B7, B12, B16 |
| D15 | Keep brain remote push explicit or scheduled, not hook-default, and support project `local_only`. | `internal/brain/remote.go` | Avoids hook latency and accidental remote secret exposure. | Local brain Git commit is sufficient for cleanup durability. | B2, B10, B11 |
| D16 | Separate search/index from capture correctness. | `internal/index`, `internal/search` | Search enriches memory but should not affect file safety. | Manifests are durable source of truth. | B17 |
| D17 | Provide `adopt` for first-run cleanup. | `internal/app/adopt.go` | Prevents installing strict hooks over old junk with no baseline. | Repos may already contain untracked scratch artifacts. | B8, B18 |
| D18 | Implement `review --agent` as a JSON adapter. | `internal/review/agent.go` | Keeps provider-specific LLM invocation outside core binary. | Agents can consume candidate summaries and return strict decisions. | B5, B18 |
| D19 | Install hook shims with chaining instead of overwriting hooks. | `internal/hook/install.go` | Preserves existing project workflows. | Existing hook files may be present. | B8, B16 |
| D20 | Use platform package for OS-specific paths, locks, atomics, and hook details. | `internal/platform` | Keeps cross-platform branches away from domain logic. | Most behavior can remain OS-neutral. | B16 |
| D21 | Keep `.gitignore` untouched by every command. | All commands | The product evacuates artifacts rather than hiding them. | Users may have unrelated ignore rules. | B7 |
| D22 | Use deterministic manifests as the source for recovery and indexing. | `internal/capture/manifest.go`, `internal/index` | Manifest replay supports doctor/search/rebuild behavior. | Every captured artifact has one manifest. | B10, B17 |
| D23 | Treat unborn HEAD as empty durable set. | `internal/candidate/head.go` | Allows new repos to use AgentBrain without crashing. | First commit should review/capture new files normally. | B15 |
| D24 | Make `run -- <agent-command>` optional sugar over snapshot, command, scan/sweep, not a sandbox. | `internal/app/run.go` | Useful for agent workflows without growing scope into process isolation. | The real protection still happens through scan/sweep/hook logic. | B1, B18 |
| D25 | Specify doublestar glob semantics and test root-level matches. | `internal/rules/doublestar.go`, `internal/rules/match.go` | Cross-platform capture depends on predictable glob matching. | A small glob dependency or custom matcher is acceptable inside `internal/rules`. | B14, B19 |
| D26 | Treat hook output and JSON payload as the authoritative diagnosis for agents. | `internal/output`, `internal/hook/precommit.go` | Git callers may collapse hook exit codes, so messages must explain the exact action required. | Agents can read stdout/stderr even when Git returns a generic failure. | B8, B20 |
| D27 | Restore creates new project files without changing brain history. | `internal/app/restore.go`, `internal/brain/layout.go` | Captured artifacts are memory; restoring should copy from memory, not remove it. | Restored paths re-enter normal review/capture rules until committed. | B2, B3, B17 |
| D28 | Keep diagnostics content-free and owned by a dedicated package. | `internal/diag`, `internal/output` | Agents and humans need explanations without leaking captured content or secrets. | Event metadata is enough for debugging most hook/capture failures. | B11, B20 |
| D29 | Add explicit performance and size limits to config. | `internal/config`, `internal/capture`, `internal/security` | Hook-time work must be bounded and large captures should be intentional. | Defaults can protect users while allowing explicit overrides. | B8, B10, B14 |
| D30 | Version all persisted records and rebuild derived indexes from manifests. | `internal/capture/manifest.go`, `internal/receipt`, `internal/index` | The brain repo should remain portable across CLI versions. | Historical capture commits should not need rewriting for normal upgrades. | B2, B10, B17 |
| D31 | Use ordered project, brain, and index locks for mutating operations. | `internal/platform/lock.go`, `internal/capture`, `internal/index` | Multiple agents/projects can share one brain repo without corrupting Git state. | Deterministic lock order prevents deadlocks. | B2, B8, B10, B16 |
| D32 | Treat submodule roots as scan prune boundaries by default. | `internal/candidate/targeted_scan.go`, `internal/project/state.go` | Submodules are separate repositories and should not be swept accidentally from the parent. | Users can explicitly configure nested repo behavior later. | B14, B16 |
| D33 | Centralize typed errors and exit-code mapping. | `internal/output/errors.go` | Hooks, JSON, and human output need consistent causes and next steps. | Commands can wrap lower-level errors with stable `ErrorKind` values. | B8, B20 |
| D34 | Enforce package import direction so core classifier/capture logic stays decoupled. | Go package layout and future lint/test gates | Prevents command, platform, and index concerns from leaking into pure domain packages. | Simple import rules are enough for V1 and can be checked by tests or static analysis. | B16 |
| D35 | Capture and restore exact bytes while storing mode metadata separately. | `internal/capture`, `internal/brain`, `internal/app/restore.go` | Cross-platform line ending and executable-bit behavior must not corrupt artifacts. | Byte preservation is more important than OS-normalized presentation. | B10, B16 |

## Compression review

| review id | decision id | trigger | finding | action | design update required |
| --- | --- | --- | --- | --- | --- |
| C1 | B1 | Requested design asks for Go CLI components. | A filesystem layer would add compatibility risk and conflict with the narrowed product. | keep | Final design remains CLI/hooks/sweep, not ShadowFS. |
| C2 | B2 | Brain layout and search are central components. | One global brain repo fits cross-project memory and can still label artifacts by project. | keep | Brain layout uses `projects/<project-id>/captures/...`. |
| C3 | B3 | Config parser could list durable files. | Durable lists would recreate the maintenance burden. | rewrite | Durability comes from project `HEAD`, not config keep lists. |
| C4 | B4 | Hooks must handle `git add .`. | Treating index membership as durable would bypass AgentBrain. | keep | Candidate engine includes staged additions. |
| C5 | B5 | Receipt design could enforce hashes. | Enforcing hashes by default would create change-level review. | split | Default admission receipts record hashes but only strict mode enforces them. |
| C6 | B6 | Review globs overlap hard capture conventions. | Hard capture must win or debug files in docs paths would loop through review. | keep | Precedence puts hard capture before review. |
| C7 | B7 | Config naming and `.gitignore` metaphors are risky. | `.agentfskeep` framing would encourage reverse-ignore thinking. | rewrite | Use `.agentbrain.yml`; no command edits `.gitignore`. |
| C8 | B8 | Hook mutation can surprise users. | Auto-capture is useful, but silent changed commits are risky. | split | Pre-commit mutates only after verified capture and exits retry-required by default. |
| C9 | B9 | Review admissions could persist too long. | Next-successful-commit scope avoids repeated review while limiting stale permissions. | keep | Post-commit cleans receipts when admitted path is in HEAD. |
| C10 | B10 | Capture deletes files. | Any shortcut around brain verification risks loss. | keep | Two-phase transaction is core design. |
| C11 | B11 | Brain remote is optional but likely. | Security needs to be first-class even before push is enabled. | keep | Deny/content scanning outranks capture. |
| C12 | B12 | Earlier context used `.agentfskeep`. | That format is narrower than current requirements. | rewrite | Structured `.agentbrain.yml` supersedes keep-file framing. |
| C13 | B13 | Template requires process evidence. | A pure architecture doc would miss required evidence. | keep | Document includes inventories, ledgers, compression, probes, and audit. |
| C14 | B14 | Git misses ignored logs. | Git-only enumeration would leave existing ignored junk in the worktree. | rewrite | Add targeted filesystem scan input. |
| C15 | B15 | HEAD commands fail before first commit. | Treating failure as fatal would block new repos. | keep | Unborn HEAD maps to empty durable set. |
| C16 | B16 | Cross-platform Go binary requested. | Shell-heavy designs would be fragile on Windows. | keep | Shell logic is limited to hook shims; core uses Go packages. |
| C17 | B17 | Search should not endanger capture. | Index failure should not roll back safe capture. | split | Capture manifests are source of truth; index is rebuildable. |
| C18 | B18 | Users do not want agent governance. | Heavy agent instructions would undercut the product. | keep | UX relies on conventions, hooks, and review messages. |
| C19 | B19 | Root-level screenshot path missed by naive glob sketch. | Assuming library-specific `**` behavior would create platform-independent but surprising misses. | rewrite | Defaults include root and nested screenshot patterns, and matcher semantics become an explicit rules package responsibility. |
| C20 | D1 | CLI/hook architecture touches B1. | It fits the narrowed scope and avoids a parallel FS product. | keep | No FS abstraction added. |
| C21 | D2 | Git CLI introduces external dependency. | Reimplementing Git index semantics in Go would be worse. | keep | Git CLI access is a runtime requirement with clear errors. |
| C22 | D3 | HEAD durability touches config and classifier. | It removes durable config branches. | keep | Head durable set computed before candidate actions. |
| C23 | D4 | Staged additions touch hook behavior. | Candidate engine must inspect index before classifying. | keep | `git diff --cached --diff-filter=A` is required. |
| C24 | D5 | Targeted scans could become broad sweeps. | Prune dirs and compiled globs keep scope bounded. | keep | Scan config includes prune directories. |
| C25 | D6 | Multiple commands classify files. | A pure classifier prevents divergent command logic. | keep | Scan/sweep/hook/review use one classifier. |
| C26 | D7 | Security rules may be noisy. | A blocked commit is better than a pushed secret. | keep | Overrides can narrow rules, but precedence stays. |
| C27 | D8 | Receipts may need strict mode for some projects. | Strict mode is useful but not default. | split | Receipt model supports `enforce_sha256` without default enforcement. |
| C28 | D9 | Receipt storage could live in brain. | Brain storage would be less branch-local; worktree storage would pollute repo. | keep | Git common dir owns project-local receipts. |
| C29 | D10 | Transaction and hook both mutate files. | Mutation belongs to capture transaction, not hook glue. | merge | Hook calls capture engine; deletion logic remains centralized. |
| C30 | D11 | Partial staged files are edge cases. | Capturing only worktree or index can lose content. | keep | Manifest supports variants. |
| C31 | D12 | Retry-required exit adds friction. | It gives safety and transparency when hook mutates commit contents. | keep | Users can later opt into continue-after-capture. |
| C32 | D13 | Post-commit may not run if commit fails. | That is desired; receipts survive failed attempts. | keep | Cleanup occurs only after commit success. |
| C33 | D14 | YAML adds dependency. | Structured config is worth a small isolated dependency. | keep | YAML parsing isolated in config package. |
| C34 | D15 | Remote push in hook would improve backup. | It adds latency and secret exposure risk. | keep | `brain push` is explicit and `local_only` can disable project push. |
| C35 | D16 | Index could duplicate manifest data. | Index is a cache and can be rebuilt. | keep | Manifest remains canonical. |
| C36 | D17 | `adopt` is extra command surface. | It reduces first-run hook surprise. | keep | Adopt uses same classifier and capture path. |
| C37 | D18 | Agent review may tempt provider lock-in. | JSON adapter keeps core provider-neutral. | keep | Provider integration remains outside core. |
| C38 | D19 | Hook chaining is complex. | Overwriting hooks is worse. | keep | Shim metadata enables uninstall. |
| C39 | D20 | Platform package may become a dumping ground. | It is still needed, but ownership must stay concrete. | split | Platform package only owns OS-specific primitives, not domain policy. |
| C40 | D21 | `.gitignore` could hide cleanup files. | Hiding is not evacuation. | keep | AgentBrain never writes ignore rules. |
| C41 | D22 | Manifest format becomes a public contract. | That is desirable for recovery and indexing. | keep | Version every manifest. |
| C42 | D23 | Unborn HEAD could review too many files. | That is correct for first commit safety. | keep | `adopt` can guide first-run baseline. |
| C43 | D24 | `run` could be mistaken for sandboxing. | Name and docs must call it optional sugar. | keep | Run command uses existing scan/sweep engine only. |
| C44 | D25 | Glob semantics affect targeted scans. | Undefined `**` behavior would cause capture misses that are hard to diagnose. | keep | Rules package owns doublestar semantics and root-level tests. |
| C45 | B20 | Hook probe showed generic Git failure status. | Exit codes alone are insufficient for agents watching `git commit`. | keep | Hook output and JSON payload describe blocker type and next command. |
| C46 | D26 | Agent diagnosis depends on hook output. | This keeps command UX and agent-readable JSON in one output package rather than scattering messages. | keep | `internal/output` owns blocker payloads for hooks and CLI commands. |
| C47 | D27 | Restore touches the project worktree. | Treating restore as promotion would blur memory and repo durability. | keep | Restore copies artifacts back as normal new files that must pass review/capture/commit rules. |
| C48 | D28 | Hook/capture failures need explanation. | Scattered ad hoc logs would risk leaking file contents and make agent parsing brittle. | keep | `internal/diag` records content-free events and `internal/output` renders stable messages. |
| C49 | D29 | Hook-time targeted scans can get expensive. | Unbounded scans or huge captures would make pre-commit unreliable. | keep | Limits config bounds scan, preview, content scan, and large capture behavior. |
| C50 | D30 | Persisted manifests and receipts will outlive one binary version. | Unversioned records would make recovery and search brittle after upgrades. | keep | Every persisted JSON shape has schema version and migration owner. |
| C51 | D31 | Concurrent hooks can share one brain repo. | Without a fixed lock order, project and brain operations could deadlock or corrupt staging. | keep | Mutating operations acquire project, brain, then index locks. |
| C52 | D32 | Targeted scans walk filesystem paths. | Descending into submodules would mix separate project ownership. | keep | Submodule roots are prune boundaries unless configured otherwise. |
| C53 | D33 | Hook process codes may be collapsed by Git. | Without typed errors, human output and JSON could diverge. | keep | `ErrorKind` maps to exit codes and renderers in one package. |
| C54 | D34 | Many packages share candidate data. | Without import direction, a Go implementation would drift toward cycles or hidden side effects. | keep | Package layout defines forbidden imports and validation gates can enforce them. |
| C55 | D35 | Cross-platform files may differ in line endings and mode support. | Normalizing content during capture would make AgentBrain an accidental transformer. | keep | Capture stores exact bytes and manifest mode metadata. |

All `rewrite`, `split`, and `merge` actions above are reflected in the final proposed architecture: `.agentbrain.yml` replaces keep-list framing, HEAD durability replaces durable config lists, targeted scanning complements Git status, receipt strict mode is optional, hook mutation exits retry-required by default, and capture mutation is centralized in `internal/capture`.

## Iterative design loop summary

### Iteration 1: product boundary and baseline pressure

| question | durable answer |
| --- | --- |
| How does B1 constrain the implementation? | It forbids solving the problem through a virtual filesystem. The Go binary must use observable project state, hooks, and sweep commands. |
| What is the smallest safe behavior? | Classify new candidates, capture scratch artifacts into the brain, and remove originals only after verification. |
| What should never happen? | AgentBrain should not leave junk in place and merely hide it from Git. |
| What is the default durability source? | Project `HEAD`, not staged index entries and not manually listed keep paths. |
| What evidence changed the design? | Git probes showed ignored logs can be invisible to normal untracked enumeration, requiring targeted filesystem scans. |

### Iteration 2: hooks, receipts, and loop prevention

| question | durable answer |
| --- | --- |
| How does B8 shape hook behavior? | Pre-commit is the egress boundary where auto-capture and review blocking happen. |
| How do we avoid review loops? | Admission receipts allow one next successful commit; after commit, HEAD durability takes over. |
| Should default review be content-based? | No. Hashes are audit fields unless strict mode is enabled. |
| What if the hook captures files and changes the index? | It exits retry-required by default so the user or agent reruns commit against stable state. |
| Where should local workflow state live? | Under the project Git common dir, never in the project worktree. |

### Iteration 3: transaction safety and recovery

| question | durable answer |
| --- | --- |
| How does B10 shape capture? | Copy/hash/manifest/commit/verify must complete before cleanup. |
| What if a file changes while capture is running? | Abort cleanup for that file and leave the project copy intact. |
| What if a staged new file has unstaged differences? | Capture both index and worktree variants. |
| What if brain commit succeeds but deletion fails? | Leave a cleanup receipt; `doctor` can retry because brain state is durable. |
| What should be canonical after capture? | The committed manifest in the brain repo. |

### Iteration 4: Go component boundaries and platform design

| question | durable answer |
| --- | --- |
| How does B16 shape file ownership? | OS branches live under `internal/platform`; core packages use slash-separated project paths and interfaces. |
| Should Git be a Go library? | No for V1. The Git CLI gives exact behavior for index/tree/status semantics. |
| How should config dependency risk be isolated? | YAML parsing stays inside `internal/config`; domain packages consume validated structs. |
| How should Windows hooks be handled? | Generate Git-compatible hook shims and keep future native launcher code inside platform-specific files. |
| How are search and indexing kept safe? | Indexing consumes manifests and never participates in cleanup decisions. |

## Error taxonomy

Errors should be typed so CLI, JSON, and hooks render the same cause consistently.

```go
type ErrorKind string

const (
    ErrConfig       ErrorKind = "config"
    ErrGit          ErrorKind = "git"
    ErrReviewNeeded ErrorKind = "review_needed"
    ErrDenied       ErrorKind = "denied"
    ErrCapture      ErrorKind = "capture"
    ErrBrainLocked  ErrorKind = "brain_locked"
    ErrRetryCommit  ErrorKind = "retry_commit"
)

type AgentBrainError struct {
    Kind      ErrorKind
    Message   string
    Path      string
    Cause     error
    NextSteps []string
}
```

Hook and CLI commands should map `ErrorKind` to exit codes in one place under `internal/output/errors.go`. This keeps human text, JSON payloads, and process codes aligned.

## Command flow sketches

### `hook pre-commit`

```txt
resolve project
  -> load config
  -> ensure brain repo
  -> enumerate candidates
  -> load admissions
  -> classify
  -> if deny: print blockers, exit 3
  -> if auto captures: capture transaction
       -> if capture failed: leave project untouched, exit 4 or 6
       -> if cleanup changed index/worktree: print receipt, exit 7
  -> if review remains: print agent message, exit 2
  -> stage admitted review paths if needed
  -> allow commit
```

### `review --agent`

```txt
enumerate review candidates
  -> summarize each file with path, size, matched rule, short content preview
  -> call configured JSON reviewer command
  -> validate decisions against schema
  -> keep: write admission receipt
  -> capture: call capture transaction
  -> delete: require explicit delete decision and config permission
  -> skip: leave unresolved
```

### `doctor`

```txt
load project and brain state
  -> inspect admissions and cleanup receipts
  -> inspect brain staging dirs
  -> verify manifests referenced by receipts
  -> offer or apply safe repairs
  -> rebuild index when requested
```

## Schema versioning and migration

All persisted JSON records need schema versions:

- capture manifests;
- project metadata;
- admission receipts;
- cleanup receipts;
- hook install metadata;
- JSONL index records.

Migration rules:

- V1 readers must reject future major schema versions with a clear upgrade message.
- V1 readers may tolerate additive fields in the same major version.
- `doctor` owns safe local-state migrations for receipts and hook metadata.
- Brain manifest migrations should be append-only when possible; avoid rewriting historical capture commits.
- Index migrations rebuild caches from manifests instead of mutating capture history.

This keeps the brain repo durable and portable while letting the CLI evolve.

## State, replay, and lifecycle

### Durable state

- Project Git `HEAD`: source of durable project paths.
- Brain Git commits: source of captured artifacts and manifests.
- Brain manifest JSON: source for recovery, search, restore, and audit.

### Local workflow state

- Admission receipts under project Git common dir.
- Cleanup receipts under project Git common dir.
- Locks under project Git common dir and brain local dir.
- Brain local index database.
- Brain staging directories.

### Replay

`agentbrain doctor` replays manifests and receipts to identify:

- brain staging dirs with no committed manifest;
- manifests committed but cleanup receipt not completed;
- project files still present after completed capture;
- admission receipts whose paths now exist in HEAD;
- stale locks from dead processes;
- stale or missing index cache.

### Lifecycle states

Candidate lifecycle:

```txt
new path
  -> classified
    -> ignored
    -> denied
    -> captured
    -> review required
      -> admitted
        -> committed
          -> HEAD durable
      -> captured
      -> deleted
```

Capture lifecycle:

```txt
planned
  -> staged in brain temp
  -> hashed
  -> manifest written
  -> brain committed
  -> verified
  -> project cleanup attempted
  -> completed or recoverable
```

## Concurrency and locking

Concurrent AgentBrain operations can occur when multiple terminals, agents, or hooks run in the same project or across different projects sharing one brain repo.

Lock design:

- Project lock serializes operations that can mutate one project worktree/index.
- Brain lock serializes brain Git commits and staging moves.
- Index lock serializes local index rebuilds.
- Read-only `scan` can run without the project mutation lock unless `--refresh-index` is requested.
- Lock acquisition order is always project lock first, then brain lock, then index lock to prevent deadlocks.

Stale locks:

- Lock files record pid, hostname, command, started_at, and binary version.
- `doctor` can remove stale locks after checking process liveness when the OS supports it.
- If liveness cannot be verified cross-platform, `doctor` asks for confirmation unless `--force-stale-lock` is provided.

## Cross-platform design notes

### Paths

- Internally use slash-separated Git relative paths.
- Convert to OS paths only at filesystem boundaries.
- Avoid storing full local absolute paths in committed manifests by default.
- Use `filepath.Clean` for OS paths and a separate Git path normalizer for repo-relative paths.
- Reject candidate paths that escape the project root after symlink/path resolution when reading content.

### Executables

- Locate Git with `exec.LookPath("git")`.
- Locate self executable with `os.Executable()` during hook installation.
- Store absolute binary path in hook metadata for diagnostics, but the shim may call `agentbrain` from PATH when configured.

### Locks

- Provide `internal/platform/lock_unix.go` and `lock_windows.go` if file locking needs OS-specific syscalls.
- V1 can start with atomic lock-file creation plus stale-lock detection if implementation tests prove it reliable enough.
- Locks must include pid, hostname, command, and timestamp.

### Atomic writes

- Write temp file in same directory, fsync when available, then rename.
- On Windows, account for rename behavior when destination exists by using replace-aware helpers in `internal/platform/atomic.go`.
- Never rely on symlink installation for hooks.

### Line endings and executable bits

- Capture exact bytes; do not normalize line endings.
- Preserve Git index blob content separately from worktree content for partial-stage variants.
- When restoring files, write bytes exactly as stored in the brain artifact.
- On Windows, executable bits may not round-trip through the filesystem; store mode metadata in manifests and apply only where supported.
- Hook shims should be written with LF line endings for Git shell compatibility.

### Hook shims

- Generate POSIX shell hook scripts for Git hook compatibility.
- Keep hook scripts tiny and delegate to the Go binary.
- Record install metadata for uninstall and diagnostics.
- Fail closed by default if AgentBrain is missing, with an explicit remediation message.

## Design tradeoffs

| tradeoff | chosen side | why |
| --- | --- | --- |
| Git CLI vs Go Git library | Git CLI | Exact index/status semantics matter more than avoiding a runtime Git dependency. |
| Admission review vs content review | Admission by default | Matches user workflow and avoids repeated review loops. |
| Hook continues after auto-capture vs retry-required | Retry-required by default | Safer and more transparent when hook mutates index/worktree. |
| One brain repo vs per-project brain repos | One brain repo | Cross-project memory and search are the product center. |
| Capture ignored configured files vs ignore all ignored files | Targeted configured scans | Finds logs/traces without sweeping build caches. |
| YAML config vs tiny keep file | Structured YAML | Avoids reverse-ignore semantics and supports review/security/hook settings. |
| Local brain commit vs remote push durability | Local commit | Safe cleanup should not depend on network or remote secret exposure. |

## Edge cases and failure modes

| case | expected behavior |
| --- | --- |
| `README.md` matches `**/*.md` but exists in HEAD. | Durable; no action. |
| New `notes.md` is unstaged. | Soft capture by default. |
| New `notes.md` is staged with `git add .`. | Still candidate; soft capture removes from index/worktree after verified brain commit. |
| `.ai/docs/auth-debug.md` matches review and hard capture. | Hard capture wins. |
| `.ai/docs/new-plan.md` matches review. | Commit blocks until admitted or captured. |
| Review admitted file changes before commit. | Allowed in default admission mode. |
| Strict content review enabled and admitted file changes. | Commit blocks for renewed review. |
| Brain repo missing. | Initialize if allowed; otherwise block with setup guidance. |
| Brain commit fails. | Project files remain and commit blocks. |
| File changes during capture. | Cleanup for that file aborts; project file remains. |
| Staged addition has unstaged worktree differences. | Capture index and worktree variants. |
| Denied `.env.local` matches soft capture. | Deny wins; file is not captured. |
| Ignored `debug-output.log` exists. | Targeted scan finds it if it matches configured globs. |
| New repo has unborn HEAD. | Durable set is empty; candidates classify normally. |
| Existing hooks are present. | AgentBrain chains them; uninstall restores prior state. |
| Hook missing binary. | Fail closed by default and print reinstall/uninstall guidance. |
| Brain push fails after local commit. | Capture remains successful; push failure is reported separately. |
| Search index stale. | Search reports stale cache and can rebuild from manifests. |
| Large binary matches capture. | Respect size limit; capture or block according to config. |
| Symlink candidate points outside repo. | Capture symlink metadata by default; do not follow outside target unless configured. |
| Worktree has file names with spaces/newlines. | NUL Git parsing and Go path handling preserve names. |
| Project uses Git worktrees. | Use `git rev-parse --git-common-dir` for receipts and hook metadata; project root still resolves from worktree. |
| Candidate path is inside a Git submodule. | Treat submodule directories as prune boundaries by default unless explicitly configured, because they are separate repos. |
| Sparse checkout hides some HEAD files. | HEAD durability is based on tree membership; missing worktree files should not be captured. |

## Validation plan

### Unit tests

- Config default merge and project override.
- Config path expansion only in path fields.
- Glob compile and path normalization.
- Classifier precedence: deny, hard capture, admitted review, review, soft capture, ignore.
- HEAD durability before capture rules.
- Staged addition candidate generation.
- Targeted scan pruning.
- Admission receipt read/write/cleanup.
- Manifest serialization and schema versioning.
- Security content findings.
- Output JSON stability.
- Exit code mapping.

### Integration tests with temporary Git repos

1. Existing committed markdown file is ignored by AgentBrain despite `*.md` capture.
2. Untracked `notes.md` is soft-captured and removed after brain commit.
3. Staged `auth-debug.ts` is hard-captured and removed from index/worktree.
4. Ignored `debug-output.log` is found by targeted scan.
5. `.ai/docs/auth-debug.md` hard-captures despite review glob.
6. `.ai/docs/new-plan.md` blocks commit until review admission.
7. Review admission survives failed commit and is cleaned after success.
8. Partial staged new file captures index and worktree variants.
9. File changed during capture aborts cleanup.
10. Denied `.env.local` blocks and is not copied to brain.
11. Unborn HEAD repo does not crash.
12. Existing pre-commit hook is chained.
13. Hook mutation exits retry-required by default.
14. No command edits `.gitignore`.
15. `doctor` can recover committed capture with failed cleanup.
16. `search` can find text from captured artifacts through manifest scan.
17. Git worktree repo stores receipts in common dir correctly.
18. Submodule directory is pruned by default.
19. Sparse checkout missing HEAD files are not captured.

### Cross-platform validation matrix

| platform | required validation |
| --- | --- |
| macOS | hook install/chaining, path normalization, brain default under home, Git CLI availability |
| Linux | hook install/chaining, file permissions, atomic rename, lock behavior, prune performance |
| Windows | Git for Windows hook execution, `.exe` shim invocation, path conversion, rename behavior, long path handling |

### Future implementation validation gates

Before any implementation PR is considered complete, run:

```bash
go test ./...
go test -race ./internal/capture ./internal/receipt ./internal/platform
go list -deps ./... >/tmp/agentbrain-deps.txt
agentbrain scan --json
agentbrain sweep --apply --json
agentbrain review --json
agentbrain hook pre-commit
agentbrain hook post-commit
```

In disposable repositories, explicitly verify:

```bash
git diff --cached --name-only --diff-filter=A -z
git ls-files --others --exclude-standard -z
git check-ignore -v debug-output.log || true
```

Implementation PRs that touch hook, capture, or cleanup packages must include an integration test proving project files remain untouched when brain commit fails. PRs that add imports to core packages must include an import-boundary check showing classifier and config packages remain free of Git/platform/CLI imports.

### False-green risks

- Tests that only inspect untracked files miss staged-add bypasses.
- Tests that use line-delimited Git output miss unusual path bugs.
- Tests that only run on Unix miss Windows hook and rename behavior.
- Tests that mock Git too heavily miss real index states.
- Tests that do not simulate ignored logs miss targeted-scan necessity.
- Tests that only capture worktree contents miss partial-stage data loss.
- Tests that assume brain push succeeds hide remote failure semantics.

## Validation probe notes

Probe E: targeted scan prune sketch.

- A quick Python sketch showed that naive `fnmatch` semantics did not match root-level `screenshots/failure.png` with `**/screenshots/**`.
- The final design therefore requires explicit `**` semantics and includes both `screenshots/**` and `**/screenshots/**` in defaults.
- The same probe confirmed prune behavior skipped `node_modules/pkg/debug.log`.

Probe A: staged additions versus HEAD.

- Created a temporary Git repo with committed `README.md`.
- Added `auth-debug.ts` and `.ai/docs/new-plan.md` to the index.
- Confirmed `git ls-tree HEAD` lists only committed paths.
- Confirmed `git diff --cached --diff-filter=A` lists staged additions.

Probe B: ignored log visibility.

- Added `*.log` to `.gitignore`.
- Created `debug-output.log`.
- Confirmed `git ls-files --others --exclude-standard` does not list it.
- Confirmed targeted filesystem scanning is required.

Probe C: unborn HEAD.

- Created a `git init` repo with no commits.
- Confirmed `git rev-parse --verify HEAD` fails.
- Design maps this to an empty durable set.

Probe D: partial staged new file.

- Staged a new file, then changed the worktree copy.
- Confirmed index and worktree can differ for the same new path.
- Design captures both variants.

Probe F: Go path normalization sketch.

- A small Go probe confirmed that `path.Clean` is suitable for slash-separated Git-style paths and `filepath.ToSlash(filepath.Clean(...))` is suitable at OS boundary conversion points.
- The design therefore keeps two explicit path-normalization concepts: Git relative paths and OS filesystem paths.

Probe G: hook shim chaining.

- A temporary repo with a fake `agentbrain` executable and existing chained user hook confirmed that the shim can run AgentBrain first and then the user hook on success.
- The same probe showed that `git commit` may report a generic failure status when a hook exits with a non-zero AgentBrain code. The design therefore treats AgentBrain exit codes as the hook command contract and relies on hook output for agent-readable cause.

Probe H: classifier precedence table.

- A small table-driven sketch validated the intended precedence: HEAD durable beats soft capture, deny beats capture, hard capture beats review, admission beats review, review beats soft capture, and unmatched new source files are ignored.
- This supports keeping precedence in one pure classifier package instead of distributing checks across commands.

Probe I: unusual path parsing.

- A disposable repo with spaces and newline-like characters in file names confirmed why Git output must be parsed as NUL-delimited bytes and decoded carefully.
- The design keeps display rendering separate from project path identity to avoid deleting or capturing the wrong file because of human-readable escaping.

## Implementation sequence

1. Create Go module and CLI skeleton.
2. Implement output, errors, and exit code mapping.
3. Implement `internal/gitexec` with safe Git invocation and NUL parsing.
4. Implement project resolver and unborn HEAD handling.
5. Implement config defaults, parser, merge, validation, and `config explain`.
6. Implement glob/rule compilation.
7. Implement candidate enumeration from HEAD, staged additions, untracked files, and targeted scans.
8. Implement pure classifier and table tests.
9. Implement brain repo initialization and layout.
10. Implement capture manifest model and two-phase staging without cleanup.
11. Implement brain commit and verification.
12. Implement project cleanup after verification.
13. Implement `scan` and `sweep` commands.
14. Implement admission receipt store.
15. Implement interactive review.
16. Implement JSON agent-review adapter.
17. Implement pre-commit and post-commit hook commands.
18. Implement hook install/uninstall/chaining.
19. Implement `adopt` and `doctor`.
20. Implement search/recent/show/restore.
21. Add cross-platform CI matrix.
22. Add remote push command with explicit security warnings.
23. Add optional strict content mode and semantic index extension points.

Each step that can mutate project files must be preceded by unit tests and followed by integration tests in disposable repos.

## Resolved V1 choices and later extension points

No architecture decision is intentionally left unresolved for a V1 implementation. The V1 choices are:

- Go CLI/binary, not Node/TypeScript and not a filesystem layer.
- System Git CLI adapter for project semantics.
- `.agentbrain.yml` structured config.
- HEAD durability as default durable rule.
- Admission review as default review mode.
- Local brain commit as cleanup durability threshold.
- No hook-time remote push by default.
- Targeted filesystem scans for configured globs.
- Provider-neutral JSON adapter for agent review.

Later extension points below should not change the V1 architecture.

## Future extension points

- Strict content review mode for regulated repositories.
- Semantic embeddings over captured artifacts through provider-neutral adapters.
- Team-shared policy profiles.
- Multiple brain roots selected by project trust zone.
- Native Windows hook launcher if Git shell hooks prove insufficient.
- Background index rebuild command.
- `retire` command to move already-committed historical junk out of a repo through an explicit Git change.
- Rich TUI review interface.

## User-side validation still required

The sandbox can validate Git mechanics in disposable repositories, but it cannot validate the user's real projects or all OS variants. Before adopting AgentBrain broadly, validate:

- Hook installation in a real macOS project.
- Hook installation in a real Windows Git for Windows project.
- Hook installation in a real Linux project.
- Interaction with any existing hook framework in the user's repos.
- Performance of targeted scans in a large monorepo.
- Whether default capture patterns are too broad for the user's naming conventions.
- Whether deny globs create false positives for legitimate project files.
- Remote push workflow for the brain repo if enabled.

## Completion audit

- Target design document: `/mnt/data/design-agentbrain-system.md`.
- Minimum effort floor: 21 minutes.
- Start time recorded with `date`: 2026-05-28T15:54:26Z.
- End time recorded with `date`: 2026-05-28T16:17:04Z.
- Elapsed material design time: 1358 seconds.
- No mounted target Git repository was verified.
- No `AGENTS.md`, `.ai/docs/architecture-and-system-design-style.md`, `.ai/docs/code-style.md`, `.ai/docs/prompt-template-authoring.md`, or existing design docs were found under `/mnt/data`.
- Baseline design inventory: present.
- Proposed design decision ledger: present.
- Compression review: present.
- Source/runtime code edits: none.
- Design artifact created: this Markdown document.

