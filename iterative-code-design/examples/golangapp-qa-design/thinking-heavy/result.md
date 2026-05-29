# Design: AgentBrain system

# Design: golang dev project quality gate protocol

## Intent and problem statement

This document designs an implementation-ready quality-gate protocol for a greenfield Go project like AgentBrain: a cross-platform CLI with Git/filesystem integration, durable state transitions, hook behavior, recovery paths, and agent-facing UX. The goal is to preserve architecture and code quality during agent-driven development without turning every commit into a slow, fragile ceremony.

The protocol is opinionated about where gates run:

```txt
fast local gates catch cheap mistakes before agents commit;
pre-commit gates prevent repo pollution and broken invariants;
PR gates prove correctness across packages and major OSes;
nightly gates do expensive security, fuzz, race, and recovery sweeps;
release gates prove artifacts, provenance, checksums, and rollback paths.
```

The core quality invariant is:

```txt
Agents can move quickly, but every path into main and every release artifact passes the same deterministic quality protocol.
```

The protocol is written for a Go CLI/binary project with the AgentBrain architecture previously designed: clear internal package boundaries, Git and filesystem side effects isolated at edges, durable capture/recovery logic in transaction-owned modules, and agent-facing messages treated as part of the product contract.

## Parsed request

```xml
<design_goal_request>
  <title>golang dev project quality gate protocol</title>
  <target_design_doc>/mnt/data/golang-dev-project-quality-gate-protocol.md</target_design_doc>
  <minimum_effort_floor_minutes>10</minimum_effort_floor_minutes>
  <context>Design an implementation-ready quality-gate protocol for a greenfield Go project like AgentBrain: cross-platform CLI, Git/filesystem integration, durable state/transactions, recovery behavior, and agent-facing UX. Focus on preserving architectural and code quality during agent-driven development. Include tooling, scripts, Makefile targets, CI jobs, hooks, static analysis, tests, security checks, dependency checks, architecture-boundary checks, cross-platform validation, and release gates. For every gate, explain the risk it catches, when it runs, exact command shape, blocking/advisory status, agent remediation guidance, and false-green risks. Produce a comprehensive design doc with goals/non-goals, recommended toolchain, repo structure, local workflow, CI workflow, test taxonomy, security/privacy checks, phased adoption plan, rejected alternatives, and validation plan.</context>
</design_goal_request>
```

## Scope and non-goals

### In scope

- Quality-gate protocol for a greenfield Go CLI project like AgentBrain.
- Cross-platform development and validation for macOS, Windows, and Linux.
- Local developer and coding-agent workflow.
- Git hooks and explicit `make`/CLI targets.
- CI workflow design with fast PR, full PR, nightly, and release jobs.
- Toolchain choices for formatting, linting, static analysis, vulnerability checks, secret scanning, tests, fuzzing, release builds, SBOM/provenance, and architecture checks.
- Gate matrix with exact command shapes, risk caught, timing, blocking/advisory status, remediation guidance, and false-green risks.
- Repo structure, package ownership, scripts, Makefile targets, and workflow file shapes.
- Durable-state, transaction, recovery, Git/filesystem, and agent-UX-specific gates.
- Phased adoption plan for a new project.

### Out of scope

- Implementing the gates in a real repo during this design task.
- Editing runtime/source code for AgentBrain.
- Selecting one hosted CI vendor as the only supported platform. GitHub Actions examples are included because they are common and concrete, but the protocol is portable.
- Replacing code review, product review, or threat modeling with automated checks.
- Requiring all expensive gates to run on every local commit.
- Designing the AgentBrain product again; this document designs quality gates for implementing that product.
- Guaranteeing security from tools alone. Security gates reduce risk and surface evidence; they do not replace judgment.

## Inputs, assumptions, and environment constraints

- The uploaded workflow template requires elapsed-time checks, a baseline design inventory, proposed decision ledger, compression review, validation, and honest reporting when no real repo is mounted.
- The prior AgentBrain design doc in `/mnt/data/design-agentbrain-system.md` defines AgentBrain as a cross-platform Go CLI/binary with hook, config, candidate enumeration, capture transaction, review receipt, brain repo layout, and recovery components.
- The prior scoped AgentBrain context emphasizes no FUSE, no virtual filesystem, no `.gitignore`-based cleanup model, and one central brain repo for non-durable agent artifacts.
- No target implementation repository is mounted in the ChatGPT sandbox. `/mnt/data` is not a Git repository.
- This design may create documentation artifacts and disposable validation probes only.
- Tool versions and CI action versions change. The protocol pins tool versions in project config and requires a scheduled tool-refresh gate rather than relying on hidden global installs.

## Current evidence and inspected files

### Files inspected

- `/mnt/data/Pasted markdown(5).md`: current ChatGPT-compatible iterative design workflow template for this request.
- `/mnt/data/Pasted markdown(4).md`: earlier copy of the same workflow template used for the AgentBrain system design.
- `/mnt/data/Pasted markdown(1).md`: earlier reusable iterative-code-design template.
- `/mnt/data/Pasted markdown.md`: prior scoped AgentBrain summary emphasizing junk capture, durable brain storage, two-phase capture, and no ShadowFS.
- `/mnt/data/design-agentbrain-system.md`: prior generated AgentBrain system design used as the main system context for this quality protocol.
- `/mnt/data`: probed for `.git`, `AGENTS.md`, `.ai/docs/architecture-and-system-design-style.md`, `.ai/docs/code-style.md`, `.ai/docs/prompt-template-authoring.md`, and existing design docs.

### External references checked

Official/current documentation was checked for current Go and tool behavior. The design relies on these facts:

- Go releases are supported until there are two newer major releases; this supports a policy of testing stable and oldstable during CI/release windows.
- `govulncheck` analyzes Go code against the Go vulnerability database and reports vulnerabilities that actually affect called code paths.
- Go fuzzing is built into the standard toolchain and is run with `go test -fuzz=...`.
- The Go race detector is built into the Go command via the `-race` flag.
- `go vet` reports suspicious Go constructs and exits non-zero when problems are reported.
- `actions/setup-go` can use `go.mod`/toolchain directives and supports module/build cache behavior.
- CodeQL supports Go analysis and GitHub-hosted runners support Go autobuild for common build systems.
- GoReleaser supports GitHub Actions release workflows and requires full history for release metadata.

### Repository evidence

No mounted target repository was verified. Under `/mnt/data`, `git status --short --untracked-files=all` returned `fatal: not a git repository`. No project guidance files were present under `/mnt/data` except previously generated design documents.

### Validation probes run during design

Disposable probes were run or designed for:

- confirming `/mnt/data` is not a Git repository;
- inspecting available design artifacts;
- checking that a minimal Go toolchain is available in the sandbox where possible;
- validating command-shape assumptions for `go test`, `go vet`, `go list`, and shell-visible target docs;
- checking that the final document exists, has required sections, and has no unresolved marker words.

The probes are evidence for the design and not implementation code for the target project.

## Baseline design inventory

| id | source | decision | location | current assumption | why it matters now | pressure signal |
| --- | --- | --- | --- | --- | --- | --- |
| B1 | uploaded workflow template | Design work must produce durable evidence: baseline inventory, proposed decision ledger, compression review, validation, and completion audit. | `/mnt/data/Pasted markdown(5).md` | Quality of a design artifact is part of the work, not a side note. | The quality-gate protocol must itself include traceability and validation evidence. | If a real repo appears, the inventory must be refreshed against actual files and workflows. |
| B2 | prior AgentBrain design | AgentBrain is a cross-platform Go CLI/binary, not a filesystem layer. | `/mnt/data/design-agentbrain-system.md` | Quality gates should validate a normal Go module and binary, not FUSE/OverlayFS behavior. | Gate design should focus on Go package boundaries, Git/process execution, filesystem safety, and CLI artifacts. | If AgentBrain later adds daemon or FS integration, platform and race gates need expansion. |
| B3 | prior AgentBrain design | Core side effects are isolated around Git commands, filesystem operations, capture transactions, hooks, and brain repo state. | `/mnt/data/design-agentbrain-system.md` architecture sections | Edge adapters can be tested separately from deterministic domain logic. | Quality gates must enforce architecture boundaries so agents do not scatter `os/exec`, `os.Remove`, or raw Git calls through the codebase. | If implementation needs new side-effect categories, add explicit internal packages and update arch checks. |
| B4 | prior AgentBrain design | Capture is two-phase: copy/hash/manifest/brain commit/verify before cleanup. | `/mnt/data/design-agentbrain-system.md` capture transaction design | Data loss is worse than leftover junk. | Tests and gates must simulate failure between each transaction phase. | If cleanup code bypasses transaction ownership, block the change. |
| B5 | prior AgentBrain design | Review is admission-based by default, not content-hash review. | `/mnt/data/design-agentbrain-system.md` review receipt design | Review receipts are user/agent workflow state, not semantic code-review artifacts. | Quality gates should test receipt scope and loop-prevention without demanding byte-level approval by default. | If regulated mode is added, strict receipt gates become opt-in tests. |
| B6 | prior AgentBrain design | Hooks are product-critical UX and may be used by agents. | `/mnt/data/design-agentbrain-system.md` hook behavior and UX contracts | Hook output is the stable diagnosis channel when Git collapses exit codes. | Gates must snapshot hook messages, JSON output, and remediation text. | If agent runners preserve richer exit codes, message stability still remains mandatory. |
| B7 | prior AgentBrain design | `.gitignore` is not the cleanup mechanism. | `/mnt/data/design-agentbrain-system.md`, prior conversation | Artifact evacuation is different from hiding files from Git. | Quality gates must include a test that no command edits `.gitignore` as a side effect. | If optional ignore integration is later introduced, it must be opt-in and separately gated. |
| B8 | prior scoped AgentBrain context | One central brain repo holds cross-project artifacts. | `/mnt/data/Pasted markdown.md` | Memory/search value comes from one durable project-labeled store. | Gates must test brain layout, manifest stability, recovery, and remote-safe secret boundaries. | If multi-store routing is introduced, tests must add per-store isolation. |
| B9 | user request | This protocol is for agent-driven development, so gates need agent remediation guidance. | Current user message | Agents need exact commands and diagnoses, not vague failure messages. | Every gate must define remediation text and false-green risks. | If future agents use structured tool APIs, JSON output schemas become blocking gates. |
| B10 | user request | The quality protocol must cover static analysis, tests, security, dependencies, architecture boundaries, cross-platform validation, and releases. | Current user message | A single `go test ./...` gate is insufficient. | The design needs layered gates with local, hook, PR, nightly, and release scopes. | If CI capacity is constrained, the protocol should move expensive gates to nightly/release, not remove them. |
| B11 | official Go docs | Go has built-in formatting, vetting, testing, fuzzing, and race detection via the standard toolchain. | Official Go command, fuzz, race, and vet docs | Prefer Go-native gates where they are strong enough. | The protocol should use `gofmt`, `go vet`, `go test`, `go test -race`, and `go test -fuzz` as first-class gates. | If Go tool behavior changes, update command shapes and compatibility matrix. |
| B12 | official Go security docs | `govulncheck` is the Go-team-backed vulnerability tool and is designed to report reachable vulnerabilities. | Official Go vulnerability docs | Dependency vulnerability gates should be low-noise and Go-aware. | `govulncheck` should be blocking in PR/release for reachable vulnerabilities, with scheduled full checks. | If govulncheck misses non-Go artifacts, supplement with OSV/Dependabot/SBOM gates. |
| B13 | official GitHub docs | GitHub Actions `setup-go` supports Go version files and caching, and CodeQL supports Go analysis. | GitHub Actions setup-go and CodeQL docs | CI should derive Go version from repo config and avoid hidden runner state. | Workflow examples should use `go-version-file: go.mod` and pinned action versions. | If a different CI provider is used, preserve the same commands and matrix semantics. |
| B14 | GoReleaser docs | GoReleaser release workflows need full Git history for release metadata. | GoReleaser GitHub Actions docs | Release gates must fetch full history and run release checks before publishing. | Release job design must use `fetch-depth: 0`, `goreleaser check`, and snapshot/release phases. | If release tooling changes, artifact/provenance requirements remain. |
| B15 | conversation and design docs | Search/indexing are rebuildable and separate from capture correctness. | AgentBrain search/indexing design | Quality gates should not make optional indexing a prerequisite for capture correctness. | Tests must isolate core transaction gates from advisory search quality gates. | If search becomes product-critical for v1, promote selected search tests to blocking. |
| B16 | prior design | Cross-platform behavior differs for paths, locks, executable bits, line endings, hook shims, and process invocation. | AgentBrain cross-platform design notes | Linux-only validation would produce false confidence. | CI matrix and platform probes are required for macOS, Windows, and Linux. | If a feature is intentionally OS-specific, it must be guarded and documented. |
| B17 | user request | Durable state/transactions and recovery behavior are core quality concerns. | Current user context | Ordinary unit tests will not catch crash-window bugs. | Recovery simulations and chaos-style transaction tests are mandatory gates. | If implementation uses external storage, recovery gates must include that backend. |
| B18 | user request | The protocol must preserve architectural and code quality during agent-driven development. | Current user context | Agents may create locally plausible but architecturally corrosive patches. | Architecture-boundary checks must be automated and blocking in PR. | If boundary checks are too brittle, rewrite them as package ownership rules rather than removing them. |

## Gate model and severity policy

Gates are grouped by when they run and whether they block.

| scope | default status | purpose |
| --- | --- | --- |
| editor/save | advisory | Keep feedback instant; never run network or slow checks. |
| pre-commit | blocking for cheap deterministic gates | Prevent obvious corruption and repo hygiene failures before Git history. |
| pre-push | blocking for medium-cost checks | Catch broader test/lint failures before PR churn. |
| PR fast | blocking | Minimum bar for review and merge queue entry. |
| PR full | blocking for changed core packages and all merge queue entries | Cross-platform and integration confidence. |
| nightly | advisory by default, blocking for main branch health dashboards | Expensive fuzz, race, CodeQL, dependency and recovery sweeps. |
| release | blocking | Artifact integrity, security evidence, reproducibility, and version hygiene. |

Blocking means the agent or developer must resolve the gate before proceeding. Advisory means the result is visible and tracked but does not block that stage. Advisory gates can become blocking after they stabilize.

## Branch protection and merge policy

A future repository should configure branch protection so that automated evidence is enforceable rather than advisory prose. Recommended required checks for `main`:

- `ci / fast`
- `ci / full (ubuntu-latest)`
- `ci / full (macos-latest)`
- `ci / full (windows-latest)`
- `codeql / analyze` once tuned
- `release-snapshot` before public release maturity

Merge queue policy:

- Required for release branches and main once the project has external users.
- Uses the same `make verify-ci` command so merge-queue behavior cannot drift from PR behavior.
- Does not require nightly fuzz/benchmark gates, but blocks if the latest nightly found a reproducible critical failure affecting touched packages.

Agent remediation if branch protection fails:

```txt
Branch protection failed because required check `<check>` is not green. Open the failed job, copy the first failing gate message, run the local command listed under remediation, then push a new commit. Do not bypass with administrator override unless this is an infrastructure outage and the risk is documented.
```

False-green risks: branch protection proves configured checks passed, not that all desired checks are configured. The workflow lint and Scorecard gates exist partly to catch missing or weakened required checks.

## Recommended toolchain

### Go and core commands

- Go: use the current stable major/minor for development and test oldstable in CI when feasible.
- `go.mod`: include `go` and `toolchain` directives once the target Go version is chosen.
- `GOTOOLCHAIN`: leave default automatic behavior for normal development unless the project needs strict reproducibility; release jobs should log `go env GOTOOLCHAIN GOVERSION`.
- `CGO_ENABLED`: default to `0` for release builds unless a dependency requires CGO; if CGO is enabled, add platform-specific release smoke tests.
- Formatting: `gofmt`; optionally `goimports` for import grouping.
- Static analysis: `go vet`, `staticcheck`, and `golangci-lint` as the orchestrated lint runner.
- Tests: `go test`, `go test -race`, `go test -coverprofile`, `go test -fuzz` for selected fuzz targets.
- Vulnerability analysis: `govulncheck` as the Go-aware blocking vulnerability gate; dependency review and OSV-family scans can supplement it.

### Security and release tooling

- Secret scanning: `gitleaks detect --source . --no-git --redact` locally/CI and provider-native secret scanning where available.
- Security static analysis: CodeQL in CI, plus optional `gosec` through `golangci-lint` or standalone if the team accepts its false-positive profile.
- Dependency update and policy: Dependabot/Renovate plus `go mod tidy`, `go mod verify`, and `govulncheck`.
- SBOM: generate CycloneDX or SPDX SBOM during release; exact implementation can use `syft` or a Go-specific CycloneDX tool.
- Release: GoReleaser for multi-platform binaries, archives, checksums, and release metadata.
- Workflow lint: `actionlint` or equivalent for GitHub Actions syntax, shell, matrix, and permission mistakes.
- Signing/provenance: cosign or equivalent signing/SLSA provenance once distribution begins.

### Tool pinning

Use a `tools` package plus install script so agents do not rely on ambient globals.

```txt
tools/
  tools.go              # blank imports for Go-installed tools where applicable
  versions.env          # versions for non-Go binaries and CI actions
scripts/
  install-tools.sh
  install-tools.ps1
```

Example install command shape:

```bash
go install honnef.co/go/tools/cmd/staticcheck@v0.6.1
go install golang.org/x/vuln/cmd/govulncheck@latest
go install github.com/securego/gosec/v2/cmd/gosec@v2.22.0
go install github.com/rhysd/actionlint/cmd/actionlint@latest
```

The exact versions should be set by the implementation repo and refreshed intentionally through the dependency-update workflow.

## Quality gate ownership map

| ownership area | gate owners | files/components | reason |
| --- | --- | --- | --- |
| Command registry | Makefile | `Makefile` | Gives agents stable target names and keeps CI readable. |
| Cross-platform script behavior | shell/PowerShell scripts | `scripts/*.sh`, `scripts/*.ps1` | Keeps OS-specific details out of Make recipes and Go domain packages. |
| Gate orchestration/reporting | Go wrapper | `tools/devgate` | Produces JSON reports, timing, and standardized remediation. |
| Architecture policy | Go arch checker | `tools/archcheck` | Enforces import/symbol boundaries using package-aware analysis. |
| Tool version policy | tools module/scripts | `tools/tools.go`, `tools/versions.env` | Prevents ambient global tool drift. |
| CI execution | workflow YAML | `.github/workflows/*.yml` | Runs the same Make/script targets on provider infrastructure. |
| Release artifact policy | GoReleaser and release scripts | `.goreleaser.yml`, `scripts/release-*` | Owns packaging, checksums, SBOM, signing, and version metadata. |
| Gate docs | repo docs | `docs/quality-gates.md`, PR template | Explains why gates exist and how agents remediate them. |

## Recommended repo structure

```txt
.
  cmd/agentbrain/main.go
  internal/
    app/                 # CLI orchestration and command registration
    config/              # .agentbrain.yml parsing, merge, explain
    classify/            # deterministic candidate classification
    candidates/          # Git status and targeted scan enumeration
    capture/             # two-phase transaction engine
    review/              # admission receipts and reviewer adapter
    brain/               # brain repo layout and metadata
    gitexec/             # all project/brain Git command execution
    fsx/                 # file copy/hash/atomic write/stat helpers
    hooks/               # pre/post-commit command behavior and hook installer
    platform/            # OS-specific paths, shims, locking, process details
    security/            # deny rules, content scans, secret redaction
    ux/                  # human/agent message rendering and JSON schemas
    recovery/            # doctor, replay, interrupted transaction handling
  pkg/                   # only stable public APIs, initially empty or absent
  testdata/
    golden/
    repos/
  tests/
    integration/
    system/
  tools/
    tools.go
    versions.env
  scripts/
    install-tools.sh
    install-tools.ps1
    check-go-mod-clean.sh
    check-go-mod-clean.ps1
    archcheck.sh
    archcheck.ps1
  .github/workflows/
    ci.yml
    nightly.yml
    release.yml
    codeql.yml
    scorecard.yml
  .golangci.yml
  .goreleaser.yml
  Makefile
  go.mod
  go.sum
```

Package ownership rule: no package except `internal/gitexec` may invoke `git`; no package except `internal/fsx`, `internal/platform`, and transaction-owned cleanup code may delete project files; no package except `internal/ux` may own user-facing phrasing; no package except `internal/review` may write admission receipts.

## Local workflow

### Human or agent loop

```bash
make setup
make verify-fast
# edit code
make fmt
make lint-fast
make test
make archcheck
git commit
```

When a pre-commit gate fails, the hook should print:

```txt
Gate: <name>
Why it blocked: <short risk>
Agent remediation: <exact command or file to edit>
If still failing: <next diagnostic command>
```

### Escalation commands

```bash
make verify          # local full gate before PR
make verify-race     # race detector gate
make verify-security # vulnerability and secret gates
make verify-release  # release dry-run and artifact checks
```

## Makefile target design

The Makefile should be a thin command registry. It should not contain core business logic that is not also callable from scripts or CI.

```makefile
GO ?= go
PKGS := ./...
COVER_DIR := .artifacts/coverage

.PHONY: setup fmt fmt-check mod-tidy-check vet lint lint-fast test test-race test-integration test-recovery test-fuzz-smoke cover archcheck security deps verify-fast verify verify-ci release-check release-snapshot clean

setup:
	./scripts/install-tools.sh

fmt:
	$(GO) fmt $(PKGS)
	gofmt -w $$(find . -name '*.go' -not -path './vendor/*')

fmt-check:
	@test -z "$$(gofmt -l $$(find . -name '*.go' -not -path './vendor/*'))" || (echo 'run make fmt'; exit 1)

mod-tidy-check:
	$(GO) mod tidy
	git diff --exit-code -- go.mod go.sum

vet:
	$(GO) vet $(PKGS)

lint-fast:
	golangci-lint run --fast ./...

lint:
	golangci-lint run ./...

archcheck:
	$(GO) run ./tools/archcheck ./...

test:
	$(GO) test -count=1 $(PKGS)

test-race:
	$(GO) test -race -count=1 ./internal/... ./cmd/...

test-integration:
	$(GO) test -count=1 -tags=integration ./tests/integration/... ./internal/...

test-recovery:
	$(GO) test -count=1 -tags=recovery ./internal/capture/... ./internal/recovery/... ./tests/system/...

test-fuzz-smoke:
	$(GO) test -run=Fuzz -fuzz=Fuzz -fuzztime=15s ./internal/config ./internal/classify ./internal/ux

cover:
	mkdir -p $(COVER_DIR)
	$(GO) test -covermode=atomic -coverprofile=$(COVER_DIR)/coverage.out $(PKGS)
	$(GO) tool cover -func=$(COVER_DIR)/coverage.out

security:
	govulncheck ./...
	gitleaks detect --source . --no-git --redact

deps:
	$(GO) mod verify
	$(GO) list -deps $(PKGS) >/dev/null

verify-fast: fmt-check mod-tidy-check vet lint-fast test archcheck

verify: fmt-check mod-tidy-check deps vet lint test cover archcheck test-integration

verify-ci: verify test-race security

release-check:
	goreleaser check

release-snapshot:
	goreleaser release --snapshot --clean

clean:
	rm -rf .artifacts dist
```

Windows support requires PowerShell equivalents for scripts that use POSIX-only features. CI should call Go or Make where Make is available, and fall back to PowerShell scripts on Windows runners if needed.

## Gate matrix

Every gate below includes risk caught, when it runs, command shape, status, agent remediation, and false-green risks.

| gate id | gate | risk caught | when it runs | exact command shape | status | agent remediation guidance | false-green risks |
| --- | --- | --- | --- | --- | --- | --- | --- |
| G1 | Go version/toolchain check | Agents or CI using inconsistent Go versions; release artifacts built with unsupported compiler. | setup, PR, release | `go version && go env GOVERSION GOTOOLCHAIN GOOS GOARCH` | blocking in CI/release, advisory locally | Use the repo `go.mod` `toolchain` directive; run `make setup`; update CI `setup-go` to use `go-version-file: go.mod`. | `go version` proves current shell only; build containers or release jobs may still differ. |
| G2 | Tool install check | Missing or ambient global tools causing non-reproducible gates. | setup, CI bootstrap | `./scripts/install-tools.sh && ./scripts/check-tools.sh` and `./scripts/install-tools.ps1; ./scripts/check-tools.ps1` | blocking | Install pinned tools; do not bypass by using globally installed linters. | Tool binaries may be present but wrong version unless version output is parsed. |
| G3 | Format write | Inconsistent Go formatting and noisy diffs. | local before commit | `make fmt` | advisory locally; blocking through G4 | Run `make fmt` and re-stage changed files. | Generated files or vendored files may be missed or included wrongly if find patterns drift. |
| G4 | Format check | Unformatted Go files reaching PR. | pre-commit, PR fast | `make fmt-check` | blocking | Run `make fmt`. | Does not check import grouping unless goimports is included. |
| G5 | Module tidy check | `go.mod`/`go.sum` drift, hidden dependency changes, flaky CI. | pre-commit if module files changed, PR fast | `make mod-tidy-check` | blocking | Run `go mod tidy`; inspect resulting `go.mod`/`go.sum`; commit intentional changes. | `go mod tidy` can be Go-version-sensitive; CI and local Go versions must match. |
| G6 | Module verify | Corrupt module cache or tampered dependencies. | PR full, release | `go mod verify` | blocking | Clear module cache if local-only; investigate if CI fails; avoid replacing dependencies casually. | Verifies module cache contents, not license or vulnerability status. |
| G7 | Dependency graph load | Broken imports or build tags missed by ordinary package list. | PR fast | `go list -deps ./... >/dev/null` | blocking | Fix imports, build constraints, and module requirements. | Does not execute tests or platform-specific tags unless matrix covers them. |
| G8 | Compile all packages | Compile errors in normal packages. | PR fast, pre-push | `go test -run '^$' ./...` | blocking | Fix compile errors before broader tests. | Does not run tests; tag-specific packages require matrix coverage. |
| G9 | Unit tests | Logic regressions in deterministic domain code. | pre-push, PR fast | `go test -count=1 ./...` | blocking | Run failing package test with `go test -run <TestName> -count=1 ./path`; fix behavior or test. | Weak tests can pass while behavior is wrong; no race detection. |
| G10 | Coverage report | Untested core paths, especially transactions and recovery. | PR full, release | `go test -covermode=atomic -coverprofile=.artifacts/coverage/coverage.out ./... && go tool cover -func=.artifacts/coverage/coverage.out` | advisory at first, blocking threshold for core packages after baseline | Add tests for uncovered capture/recovery/config branches; avoid gaming coverage with trivial assertions. | High coverage does not prove edge-case quality; generated or CLI-only code may distort totals. |
| G11 | Race detector | Data races in locks, concurrent scans, recovery, and Git command orchestration. | PR full for core, nightly full, release | `go test -race -count=1 ./internal/... ./cmd/...` | blocking in PR full/release; advisory nightly dashboard for expensive packages | Fix shared state; prefer immutable configs and explicit locks. | Race detector only finds races on executed paths; Windows/macOS coverage may differ. |
| G12 | Integration tests with temp repos | Incorrect Git/filesystem behavior under real commands. | PR full, release | `go test -count=1 -tags=integration ./tests/integration/... ./internal/...` | blocking | Reproduce with test temp repo; fix command invocation or filesystem behavior. | Temp repos may not match user hook frameworks or large monorepos. |
| G13 | Recovery tests | Data loss during capture crash windows and partial cleanup. | PR full for transaction changes, nightly, release | `go test -count=1 -tags=recovery ./internal/capture/... ./internal/recovery/... ./tests/system/...` | blocking for transaction/recovery changes and release | Add phase-specific fixture; prove source remains until brain commit verifies. | Simulated crash points may miss OS-level fsync or antivirus interference. |
| G14 | Golden CLI output | Agent-facing messages drift or lose remediation clarity. | PR fast for UX changes | `go test -count=1 ./internal/ux/... ./cmd/...` | blocking | Update golden only when message contract intentionally changes; include remediation command. | Golden tests can bless bad UX if reviewers accept snapshots without reading them. |
| G15 | JSON schema output | Agents cannot parse gate or command results reliably. | PR fast | `go test -count=1 ./internal/ux/... ./internal/review/...` | blocking | Update schema versions and compatibility tests together. | Tests may cover schema shape but not downstream agent interpretation. |
| G16 | Hook install/uninstall tests | Hooks overwritten, existing hooks broken, or uninstall removes user code. | PR full, release | `go test -count=1 -tags=integration ./internal/hooks/... ./tests/integration/hooks/...` | blocking | Preserve existing hooks with shim/chaining; add tests for missing executable and Windows shims. | Git-for-Windows and shell availability can differ from Linux temp repos. |
| G17 | Architecture boundary check | Agents scatter raw Git/filesystem/process calls through domain packages. | pre-commit, PR fast | `go run ./tools/archcheck ./...` | blocking | Move side-effect code into `internal/gitexec`, `internal/fsx`, `internal/platform`, or transaction-owned package; update allowlist only with design note. | Text-based checks can miss indirect side effects; AST checks can miss generated code unless included. |
| G18 | Import cycle/package ownership | Architectural erosion and impossible reuse. | PR fast | `go list -json ./...` then `go run ./tools/importcheck` | blocking | Break cycle by moving interface to narrower package or inverting dependency. | `go list` only sees active build tags. |
| G19 | `go vet` | Suspicious constructs such as bad printf args and common mistakes. | pre-push, PR fast | `go vet ./...` | blocking | Fix vet finding or add narrow documented suppression where supported. | Vet is heuristic and does not find all logic bugs. |
| G20 | Staticcheck | Deeper static quality issues not caught by vet. | PR fast | `staticcheck ./...` or via `golangci-lint run` | blocking | Fix finding; avoid broad ignores; justify package-level suppressions. | Tool can lag new Go releases; suppressed findings can hide real issues. |
| G21 | Golangci-lint full | Consistent lint bundle and security/style checks. | PR full, release | `golangci-lint run ./...` | blocking | Fix findings; if rule is too noisy, change `.golangci.yml` with a rationale in PR. | Aggregated linters can be disabled accidentally; config drift needs review. |
| G22 | Generated files clean | Generated docs/schema/completion files stale. | PR fast | `go generate ./... && git diff --exit-code -- . ':!dist/**'` | blocking only if project uses generation | Run `go generate ./...`; commit generated outputs if they are repo-owned. | If generators depend on network or local time, output may be nondeterministic. |
| G23 | Secret scan | Secrets in source, test fixtures, logs, captured artifacts. | pre-commit advisory/blocking configurable, PR, release | `gitleaks detect --source . --no-git --redact` | blocking in CI/release; local blocking after baseline | Remove secret, rotate credential, add test fixture allowlist only with fake values. | Secret scanners miss novel formats and may flag fake fixtures. |
| G24 | Govulncheck | Reachable vulnerable Go dependency or stdlib path. | PR full, nightly, release | `govulncheck ./...` | blocking in PR/release for reachable high/critical findings | Upgrade dependency, remove call path, or document temporary risk exception with expiry. | May not catch non-Go tools or vulnerabilities without reachable call evidence. |
| G25 | Dependency review | Risky new dependencies, license changes, supply-chain concerns. | PR | GitHub dependency-review action or `osv-scanner --lockfile=go.sum` | blocking for high severity and disallowed licenses | Prefer stdlib or existing dependency; pin minimal needed module; explain why dependency is necessary. | Review depends on accurate advisory/license databases. |
| G26 | CodeQL | Security bugs not found by local linters. | PR or scheduled, release branch | GitHub CodeQL workflow with Go analysis | blocking for high/critical alerts before release; advisory during early adoption | Fix alert, mark false positive with justification, add regression test. | CodeQL can miss project-specific invariants and may require custom queries. |
| G27 | OpenSSF Scorecard | Risky repo security posture: branch protection, token permissions, maintained status. | nightly, release readiness | `scorecard --repo=<repo> --format=json` or OpenSSF Scorecard action | advisory until release, then blocking for selected checks | Enable branch protection, pinned actions, minimal token permissions, dependency update automation. | Score is broad and may penalize intentional private/internal choices. |
| G28 | Fuzz smoke | Parser/config/classifier panics on unusual inputs. | PR full for touched packages | `go test -run=Fuzz -fuzz=Fuzz -fuzztime=15s ./internal/config ./internal/classify ./internal/ux` | blocking smoke | Minimize crashing corpus; add regression test and seed. | Short fuzz time is shallow; platform coverage matters. |
| G29 | Nightly fuzz campaign | Deep input exploration for config, manifests, path parsing, UX schema. | nightly | `go test -run=Fuzz -fuzz=Fuzz -fuzztime=10m ./internal/config ./internal/classify ./internal/capture ./internal/ux` | advisory initially; blocking for release branch if reproducible crash | Commit crashing inputs under `testdata/fuzz`; fix panic or invalid state. | Fuzzing can be nondeterministic and may miss semantic bugs without strong invariants. |
| G30 | Cross-platform matrix | Linux-only assumptions around paths, locks, hooks, line endings, executable bits. | PR full, release | GitHub matrix: `ubuntu-latest`, `macos-latest`, `windows-latest`; run `make verify-ci` or platform equivalents | blocking | Fix path handling through `internal/platform`; add OS-specific tests only at edges. | Hosted runners differ from user machines and Git installations. |
| G31 | Filesystem permission/atomicity tests | Unsafe deletes, non-atomic writes, symlink escapes, lock-file bugs. | PR full for fs/capture changes, nightly | `go test -count=1 -tags=integration ./internal/fsx/... ./internal/capture/... ./tests/system/fs/...` | blocking for affected packages | Use safe path resolution, write-temp-then-rename, lock abstraction; add regression fixture. | OS filesystems and antivirus/sync tools can behave differently. |
| G32 | Git behavior tests | Incorrect use of Git plumbing, staged additions, unborn HEAD, ignored files. | PR full for git/candidate changes, release | `go test -count=1 -tags=integration ./internal/gitexec/... ./internal/candidates/... ./tests/integration/git/...` | blocking | Add fixture repo and assert exact candidate set and command argv. | Different Git versions and user configs can alter behavior; set temp HOME/GIT_CONFIG. |
| G33 | Transaction invariant/property tests | Capture cleanup happens before durable brain commit or manifest mismatch. | PR full, release | `go test -count=1 ./internal/capture/... -run 'TestTransaction&#124;TestInvariant'` | blocking | Keep deletion inside transaction engine; assert phase order and hashes. | Unit-level phase mocks may not prove fsync/rename behavior. |
| G34 | Recovery doctor tests | `doctor` fails to replay interrupted state or cleans wrong files. | PR full, release | `go test -count=1 ./internal/recovery/... ./cmd/... -run Doctor` | blocking | Add interrupted-state fixture and prove idempotent recovery. | Fixtures may not reflect concurrent process crashes. |
| G35 | Agent remediation copy check | Gates produce vague errors agents cannot act on. | PR fast | `go test -count=1 ./internal/ux/... -run Remediation` | blocking | Every blocking gate message must include command, reason, and next diagnostic. | Messages can be technically correct but still too long/noisy. |
| G36 | CLI help/completion test | Commands drift from docs; flags missing; agent cannot discover behavior. | PR fast, release | `go run ./cmd/agentbrain --help >/tmp/help.txt && go test ./internal/ux/...` | blocking | Update Cobra/flag definitions, docs, and completions together. | Help text test may not cover all subcommands unless enumerated. |
| G37 | Documentation examples | README/design examples rot. | PR full, release | `go test ./docs/...` if doc tests exist, plus `go run ./tools/checkdocs` | advisory early, blocking before release | Update docs with actual command output generated from CLI where possible. | Markdown snippets can be syntactically valid but operationally incomplete. |
| G38 | Performance benchmarks | Transaction/search operations become too slow for hooks. | nightly, release | `go test -bench=. -benchmem ./internal/capture ./internal/candidates ./internal/search` | advisory with budgets; blocking release for severe regression | Profile hot path; prune scans; batch Git calls; add benchmark fixture. | Microbenchmarks may not match monorepo reality. |
| G39 | Size/build artifact check | Binary size or build flags regress; release artifacts missing. | release | `go build -trimpath -ldflags "-s -w -X main.version=$VERSION" ./cmd/agentbrain` | blocking | Fix build tags, embedded assets, version injection, or release config. | Size alone does not indicate runtime performance or correctness. |
| G39b | Release environment check | CGO/toolchain/env drift changes binaries or platform support. | release | `go env GOVERSION GOTOOLCHAIN GOOS GOARCH CGO_ENABLED` and `goreleaser build --snapshot --clean` | blocking | Align `.goreleaser.yml`, `go.mod` toolchain, and CGO policy; add platform smoke if CGO is enabled. | Env logging proves settings, not that downstream package managers use the same binary. |
| G40 | Release config check | Broken release packaging, missing archives, wrong platforms. | release PR and tag | `goreleaser check && goreleaser release --snapshot --clean` | blocking | Fix `.goreleaser.yml`; ensure full Git history in release job. | Snapshot release does not prove publishing credentials. |
| G41 | SBOM generation | Release lacks dependency transparency. | release | `syft packages dir:. -o cyclonedx-json=dist/sbom.cdx.json` or equivalent | blocking before public release | Fix SBOM tool config; attach SBOM to release. | SBOM can omit dynamic/runtime dependencies and local tools. |
| G42 | Artifact checksum/signing | Users cannot verify binaries; artifacts can be tampered with. | release | `cosign sign-blob --yes dist/*checksums.txt` or configured signing command | blocking for public release | Configure signing identity, OIDC, or key management; publish verification instructions. | Signing proves signer identity, not code correctness. |
| G43 | Reproducible build smoke | Release artifacts vary unexpectedly between local and CI. | release | `goreleaser build --snapshot --clean && git diff --exit-code -- dist/manifest.json` or project-specific reproducibility script | advisory initially, blocking after release maturity | Remove timestamps, absolute paths, and nondeterministic packaging inputs. | Full bit-for-bit reproducibility may be hard across OS/toolchain differences. |
| G44 | CI workflow lint | Workflow syntax or permissions errors. | PR fast for workflow changes | `actionlint .github/workflows/*.yml` | blocking for workflow changes | Fix YAML, shell, matrix, and permissions issues. | Does not execute workflows or prove action behavior. |
| G45 | Minimal GitHub token permissions | CI jobs overprivileged, secrets exposed to PRs. | PR for workflows, release | review workflow `permissions:` plus Scorecard/CodeQL checks | blocking for release workflows | Set `contents: read` by default; grant write only in release job. | Static review may miss inherited org-level permissions. |
| G46 | License/header policy | Unclear licensing for distributed binary and dependencies. | PR full, release | `go-licenses check ./...` or selected license tool | advisory early, blocking before public release | Replace disallowed dependency or document exception. | License tools can misclassify modules or miss transitive native assets. |
| G47 | AgentBrain-specific no `.gitignore` mutation | AgentBrain implementation regresses into hiding junk instead of evacuating it. | PR fast for command/capture changes | `go test -count=1 ./internal/... -run NoGitignoreMutation` | blocking | Remove `.gitignore` writes; add explicit opt-in config if ever required. | Test must cover command paths that touch project files. |
| G48 | AgentBrain-specific candidate precedence | Hard capture, deny, review, and HEAD durability order regresses. | pre-commit, PR fast | `go test -count=1 ./internal/classify/...` | blocking | Update classifier table tests; do not scatter precedence conditionals. | Tests may miss path normalization or OS separator cases. |
| G49 | AgentBrain-specific receipt loop | Accepted review items repeatedly block commits. | PR full | `go test -count=1 ./internal/review/... ./internal/hooks/... -run Receipt` | blocking | Ensure next-commit scope and post-commit cleanup; preserve receipts on failed commit. | Hook execution through Git can still differ from unit simulation. |
| G50 | AgentBrain-specific brain layout migration | Manifest/schema changes break old captured artifacts. | PR full for schema changes, release | `go test -count=1 ./internal/brain/... ./internal/recovery/... -run Migration` | blocking | Add schema migrator or reader compatibility; never silently discard old captures. | Tests usually cover known old schemas only. |
| G51 | AgentBrain-specific denied content boundary | Secrets captured into remote-capable brain. | PR fast and security | `go test -count=1 ./internal/security/... ./internal/classify/...` plus `gitleaks` | blocking | Deny-first classification; redact logs; add high-confidence secret fixtures. | Secret detectors can miss custom tokens or flag fake data. |
| G52 | AgentBrain-specific restore safety | Restore overwrites project files or escapes repo boundaries. | PR full | `go test -count=1 -tags=integration ./internal/brain/... ./cmd/... -run Restore` | blocking | Require explicit overwrite flags, safe path resolution, and dry-run output. | Symlink behavior may vary by OS and privilege. |
| G53 | AgentBrain-specific search rebuildability | Search index becomes source of truth and corrupts retrieval/recovery. | PR full for search changes | `go test -count=1 ./internal/search/... -run Rebuild` | blocking for search package | Rebuild index from manifests; never require index for capture correctness. | Lexical search tests do not prove semantic retrieval quality. |
| G54 | Dependency freshness | Old dependencies accumulate security/compatibility risk. | scheduled weekly | Renovate/Dependabot PRs plus `make verify-ci` | advisory until security fix, then blocking | Update dependencies in small PRs; read changelogs; run full matrix. | Automated updates can pass tests but change behavior subtly. |
| G55 | Maintainer release checklist | Human release skips required evidence. | release | `make release-checklist` producing a checked markdown/JSON report | blocking | Complete all required evidence: CI green, SBOM, checksums, signing, changelog, rollback. | Checklist can become ritual if not tied to actual artifacts. |

## Architecture-boundary checks

Architecture checks should be implemented as a small Go tool under `tools/archcheck`, not as a pile of grep commands. It should use `go/packages` or `go list -json` output and enforce rules such as:

```yaml
rules:
  - name: only-gitexec-shells-out-to-git
    forbid_imports:
      packages: ["os/exec"]
      except:
        - internal/gitexec
        - internal/platform
        - tools/**
  - name: filesystem-delete-owned-by-safe-packages
    forbid_symbols:
      - os.Remove
      - os.RemoveAll
    except:
      - internal/fsx
      - internal/capture
      - internal/recovery
  - name: ux-messages-owned-by-ux-package
    forbid_string_markers:
      - "AgentBrain blocked"
      - "Run `agentbrain"
    except:
      - internal/ux
      - cmd/agentbrain
  - name: review-receipts-owned-by-review-package
    forbid_path_writes_matching:
      - "agentbrain/admissions"
    except:
      - internal/review
  - name: domain-does-not-import-platform
    forbid_import_edges:
      - from: internal/classify
        to: internal/platform
      - from: internal/config
        to: internal/gitexec
```

The check should output both human and JSON diagnostics:

```bash
go run ./tools/archcheck ./...
go run ./tools/archcheck --json ./... > .artifacts/archcheck.json
```

Agent remediation message:

```txt
Architecture gate failed: internal/classify imported os/exec.
Move Git/process behavior into internal/gitexec and pass deterministic data into classify.
Run: go run ./tools/archcheck ./...
```

False-green risks: reflection, indirect side effects, and generated code can hide architectural drift. The check must be backed by code review and package ownership docs.

## CI workflow design

### `.github/workflows/ci.yml`

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  fast:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v6
        with:
          go-version-file: go.mod
          cache-dependency-path: go.sum
      - run: make setup
      - run: make verify-fast
  full:
    needs: fast
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v6
        with:
          go-version-file: go.mod
          cache-dependency-path: go.sum
      - run: make setup
      - run: make verify-ci
```

On Windows, either use `make` through a preinstalled environment or call PowerShell wrappers:

```yaml
      - shell: pwsh
        run: ./scripts/verify-ci.ps1
```

### `.github/workflows/nightly.yml`

```yaml
name: nightly
on:
  schedule:
    - cron: '17 3 * * *'
  workflow_dispatch:
permissions:
  contents: read
  security-events: write
jobs:
  deep:
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v6
        with:
          go-version-file: go.mod
      - run: make setup
      - run: make test-fuzz-nightly
      - run: make test-recovery
      - run: make security
      - run: make release-snapshot
```

### `.github/workflows/codeql.yml`

```yaml
name: codeql
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: '43 2 * * 1'
permissions:
  contents: read
  security-events: write
jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v6
        with:
          go-version-file: go.mod
      - uses: github/codeql-action/init@v4
        with:
          languages: go
      - run: make deps
      - uses: github/codeql-action/analyze@v4
```

### `.github/workflows/release.yml`

```yaml
name: release
on:
  push:
    tags: ['v*']
permissions:
  contents: write
  id-token: write
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-go@v6
        with:
          go-version-file: go.mod
          cache-dependency-path: go.sum
      - run: make setup
      - run: make verify-ci
      - run: make release-check
      - uses: goreleaser/goreleaser-action@v7
        with:
          distribution: goreleaser
          version: '~> v2'
          args: release --clean
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

Release workflow should add SBOM/signing steps before public distribution maturity. Those can be implemented through GoReleaser hooks or explicit steps.

## Test taxonomy

| test type | packages | command | primary risks caught | notes |
| --- | --- | --- | --- | --- |
| Pure unit | `internal/config`, `internal/classify`, `internal/ux` | `go test -count=1 ./internal/config ./internal/classify ./internal/ux` | deterministic logic regressions | No filesystem/Git side effects. |
| Contract/golden | `internal/ux`, `cmd/agentbrain` | `go test -count=1 ./internal/ux ./cmd/...` | agent-facing text/schema drift | Golden updates require review. |
| Integration Git | `internal/gitexec`, `internal/candidates`, hooks | `go test -tags=integration ./internal/gitexec ./internal/candidates ./internal/hooks` | real Git command behavior | Set temp HOME and Git config. |
| Integration filesystem | `internal/fsx`, `internal/capture` | `go test -tags=integration ./internal/fsx ./internal/capture` | symlinks, atomic writes, permissions | Matrix across OS. |
| Transaction/recovery | `internal/capture`, `internal/recovery` | `go test -tags=recovery ./internal/capture ./internal/recovery ./tests/system/...` | crash windows and idempotent cleanup | Include phase fault injection. |
| CLI system | `tests/system` | `go test -tags=system ./tests/system/...` | end-to-end command behavior | Exercises built binary where possible. |
| Race | core packages | `go test -race ./internal/... ./cmd/...` | data races | Runtime-path dependent. |
| Fuzz | config/classify/manifest/UX parsers | `go test -fuzz=Fuzz -fuzztime=...` | panics, parser edge cases | Nightly for deep runs. |
| Benchmarks | scan/capture/search | `go test -bench=. -benchmem ...` | hook performance regressions | Release budgets. |

## Security and privacy checks

Security gates must focus on both project code and AgentBrain-specific privacy boundaries.

| area | gate | command | policy |
| --- | --- | --- | --- |
| Reachable Go vulns | govulncheck | `govulncheck ./...` | Blocking for reachable high/critical in PR/release. |
| Secrets | gitleaks/provider secret scanning | `gitleaks detect --source . --no-git --redact` | Blocking after baseline; false positives allowed only for fake fixtures. |
| Code scanning | CodeQL | GitHub CodeQL workflow | Blocking for release high/critical alerts. |
| Dependency updates | Dependabot/Renovate | provider workflow | Advisory until security update, then blocking. |
| License | go-licenses or equivalent | `go-licenses check ./...` | Blocking before public release. |
| SBOM | syft/CycloneDX | `syft packages dir:. -o cyclonedx-json=dist/sbom.cdx.json` | Blocking before public release. |
| Signing | cosign/GPG | release signing command | Blocking for public release. |
| Token permissions | workflow review/Scorecard | Scorecard action plus manual review | Blocking for release workflows. |
| AgentBrain privacy | deny and redaction tests | `go test ./internal/security ./internal/classify` | Blocking for any capture/security change. |

Privacy-specific AgentBrain rules:

- Never log full denied content in hook output.
- Redact candidate snippets by default in agent-facing messages.
- Do not push brain artifacts from pre-commit.
- Test that denied files are not captured into the brain repo.
- Test that JSON diagnostics do not leak secret values.

## Dependency policy

Dependency gate rules:

1. Prefer stdlib for filesystem, hashing, process execution, and path logic.
2. New dependencies require a PR note explaining why stdlib is insufficient.
3. All dependency changes require `make mod-tidy-check`, `go mod verify`, `go list -m all`, and `govulncheck ./...`.
4. Dependencies used only in tools should live under `tools/tools.go` or a separate tools module if they bloat the main module.
5. Release artifacts must include dependency SBOM.
6. Generated dependency update PRs must run the full CI matrix.

Agent remediation for dependency failures:

```txt
Dependency gate failed.
Run:
  go mod tidy
  go mod verify
  govulncheck ./...
If you added a new dependency, add a short PR note explaining why stdlib or an existing module is insufficient.
```

## Pull request and agent handoff protocol

Agent-driven PRs should include a compact quality report instead of prose confidence. The PR template should ask for:

```markdown
## Quality gate evidence

- [ ] `make verify-fast`
- [ ] `make verify`
- [ ] `make security` when dependencies, capture, logs, or privacy behavior changed
- [ ] Cross-platform CI green or not applicable because this is docs-only
- [ ] Architecture boundary changes explained
- [ ] New dependency rationale included

## Agent notes

- Commands run:
- Gates not run and why:
- Known false-green risks:
- Files intentionally generated:
```

Agent remediation if template is incomplete:

```txt
PR quality evidence is incomplete. Run `make verify` and update the Quality gate evidence section with exact commands run. If a gate was skipped, state the reason and the risk.
```

Blocking status: advisory during early development, blocking before merge once CI can verify the evidence fields.

False-green risk: agents may check boxes without running commands. CI must be authoritative for required gates and should treat the PR template as context, not proof.

## Hooks and local quality gates

### Pre-commit hook

Recommended hook shim:

```bash
#!/usr/bin/env bash
set -euo pipefail
agentbrain-dev gate pre-commit
```

For the actual project, this can call `make verify-fast` plus AgentBrain-specific hook tests:

```bash
make fmt-check
make mod-tidy-check
make vet
make lint-fast
make test
make archcheck
```

Blocking status: yes, but keep under a reasonable local latency budget. If `verify-fast` exceeds the budget, move expensive checks to pre-push/PR.

False-green risks: local hooks can be bypassed with `--no-verify`, missing tool installs, or different OS behavior. PR gates must repeat critical checks.

### Pre-push hook

```bash
make verify
```

Blocking status: optional locally, but recommended for agents that can run medium-cost gates before opening PR.

False-green risks: pre-push may not run for all workflows; CI remains authoritative.

## Agent-facing UX requirements for gates

Every blocking gate must emit:

```json
{
  "gate": "archcheck",
  "status": "blocked",
  "risk": "domain package imported os/exec",
  "remediation": [
    "Move process execution into internal/gitexec or internal/platform.",
    "Run go run ./tools/archcheck ./..."
  ],
  "docs": ["docs/quality-gates.md#architecture-boundary-checks"]
}
```

Human output can be friendlier, but JSON is the stable automation contract.

Rules:

- Do not only say “lint failed.” Name the gate and the risk.
- Do not tell agents to “fix tests” without a package/test command.
- Include retry command and where to look.
- Redact secrets and sensitive file contents.
- Make suggested commands copy-pasteable on the current platform when possible.

## Gate wrapper and report schema

The project should expose a tiny repo-local gate wrapper so local hooks, CI, and agents all receive the same diagnostics. The wrapper can live under `tools/devgate` and be invoked through Make targets. It should not replace Make; it should normalize gate execution, timing, JSON reports, and remediation messages.

Command shapes:

```bash
go run ./tools/devgate run --scope=pre-commit --json
go run ./tools/devgate run --scope=pr-fast --json > .artifacts/gates/pr-fast.json
go run ./tools/devgate explain archcheck
```

Report schema:

```json
{
  "schemaVersion": "quality.gate.report/v1",
  "scope": "pr-fast",
  "startedAt": "2026-05-28T22:00:00Z",
  "finishedAt": "2026-05-28T22:01:12Z",
  "status": "blocked",
  "gates": [
    {
      "id": "G17",
      "name": "archcheck",
      "status": "blocked",
      "blocking": true,
      "risk": "domain package imported os/exec",
      "command": "go run ./tools/archcheck ./...",
      "remediation": [
        "Move process execution into internal/gitexec or internal/platform.",
        "Run go run ./tools/archcheck ./..."
      ],
      "falseGreenRisks": [
        "generated code may be excluded",
        "reflection can hide indirect side effects"
      ],
      "artifacts": [".artifacts/archcheck.json"]
    }
  ]
}
```

Wrapper ownership rules:

- `tools/devgate` owns orchestration and report formatting only.
- Individual gates remain normal commands and Make targets so developers can run them directly.
- CI uploads `.artifacts/gates/*.json` on failure.
- Hook shims may call `tools/devgate`, but PR CI remains authoritative.
- The wrapper must never hide command output; it should summarize and point to full logs.

False-green risk: a wrapper can report success while a nested command was skipped because of misconfiguration. The wrapper must log the resolved command list and fail if any configured blocking command is missing.

## Static analysis configuration

### `.golangci.yml` shape

```yaml
run:
  timeout: 5m
  tests: true
  modules-download-mode: readonly
linters:
  enable:
    - govet
    - staticcheck
    - errcheck
    - ineffassign
    - unused
    - misspell
    - gosec
    - revive
    - unparam
    - bodyclose
    - noctx
issues:
  max-issues-per-linter: 0
  max-same-issues: 0
  exclude-rules:
    - path: _test\.go
      linters: [gosec]
      text: "G304"
```

Rules for changing lint config:

- Any new disable/exclude requires a comment explaining why.
- Broad package excludes are rejected unless tied to generated code.
- Lint config changes run full PR CI and require human review.

## Release gates

Release is the strictest path. A release tag must satisfy:

1. `make verify-ci` green on Linux, macOS, Windows.
2. `govulncheck ./...` clean or accepted documented exception.
3. CodeQL high/critical alerts resolved or accepted with expiry.
4. `goreleaser check` passes.
5. `goreleaser release --snapshot --clean` produces expected platform artifacts.
6. SBOM generated and attached.
7. Checksums generated and signed.
8. Changelog generated from commits or release notes.
9. Binary version metadata embedded and verified with `agentbrain version --json`.
10. Rollback note written: previous tag, install downgrade command, known migration implications.

Release checklist output should be machine-readable:

```bash
make release-checklist > .artifacts/release-checklist.json
```

Blocking status: all release gates block public release.

False-green risks: green release artifacts do not prove user install paths, Homebrew/Scoop integration, or real enterprise endpoint behavior. Add smoke tests for installation channels once those channels exist.

## Phased adoption plan

### Phase 0: Project bootstrap

- Add repo structure, Makefile, minimal CI fast workflow.
- Add `go.mod`, `.golangci.yml`, and `tools` pinning.
- Blocking gates: format, mod tidy, unit tests, vet.

### Phase 1: Architecture and transaction safety

- Add `archcheck`.
- Add integration temp-repo tests.
- Add capture transaction invariant tests.
- Blocking gates: archcheck, integration Git/fs tests for touched packages, transaction unit tests.

### Phase 2: Agent-facing UX and hooks

- Add golden output and JSON schema tests.
- Add hook install/uninstall tests.
- Add pre-commit hook recommended path.
- Blocking gates: UX contract, hook tests, JSON schema.

### Phase 3: Security and recovery hardening

- Add govulncheck, gitleaks, security package tests, recovery doctor tests.
- Blocking gates: govulncheck, secret scan, denied-content tests, recovery tests.

### Phase 4: Cross-platform CI and release readiness

- Add macOS/Windows/Linux matrix.
- Add GoReleaser snapshot.
- Add SBOM/checksum/signing gates.
- Blocking gates: full matrix, release check, SBOM, signing before public release.

### Phase 5: Deep quality and maintenance

- Add nightly fuzzing, race, benchmarks, CodeQL, Scorecard, dependency update automation.
- Advisory initially; promote to blocking once stable and tuned.

## Proposed design decision ledger

| id | decision | location | reason | assumption | related baseline ids |
| --- | --- | --- | --- | --- | --- |
| D1 | Define layered quality scopes: editor, pre-commit, pre-push, PR fast, PR full, nightly, release. | Gate model section, CI workflows | Prevents every check from running everywhere while preserving confidence. | Developers and agents can handle stage-specific feedback. | B9, B10 |
| D2 | Use Makefile as a thin command registry with scripts for cross-platform details. | Makefile target design, scripts directory | Gives agents stable commands while avoiding hidden business logic in Make. | Windows can use PowerShell wrappers where GNU Make is unavailable. | B16 |
| D3 | Pin tool versions through repo-owned tool install scripts. | tools and scripts sections | Avoids ambient global tools and inconsistent agent environments. | The project can periodically refresh tool versions intentionally. | B9, B13 |
| D4 | Prefer Go-native gates first: `gofmt`, `go vet`, `go test`, race, fuzz, govulncheck. | Recommended toolchain, gate matrix | Uses stable language ecosystem tools before adding third-party complexity. | Go-native tools cover the base quality surface. | B11, B12 |
| D5 | Add `tools/archcheck` as a Go AST/package-aware boundary gate. | Architecture-boundary checks | Prevents architectural erosion by agents without relying on review memory. | Package ownership rules can be expressed mechanically. | B3, B18 |
| D6 | Make transaction/recovery tests first-class gates, not optional system tests. | Test taxonomy, G13, G33, G34 | Durable-state bugs are core product risks. | Fault injection can simulate meaningful crash windows. | B4, B17 |
| D7 | Treat agent-facing UX as a tested contract. | UX requirements, G14, G15, G35 | Agents need parseable and actionable failures. | Golden and JSON schema tests can stabilize messages. | B6, B9 |
| D8 | Keep CodeQL/Scorecard/security scans separate from fast local loops. | CI workflow and security sections | Security scans matter but are too expensive/noisy for every local commit. | PR/nightly/release scopes can carry heavier checks. | B10, B13 |
| D9 | Release gates require matrix green, release snapshot, SBOM, checksums, signing, and rollback evidence. | Release gates | A CLI binary needs artifact integrity and user install confidence. | Public release maturity justifies stricter gates. | B14, B16 |
| D10 | Cross-platform matrix is blocking before release and for PR full. | CI workflow, G30 | AgentBrain touches paths, Git hooks, and filesystem behavior. | Hosted runners are adequate first-line OS coverage. | B16 |
| D11 | Keep indexing/search quality advisory unless search is touched or release-critical. | Gate matrix G53 | Search is rebuildable and separate from capture correctness. | Capture correctness is more important than retrieval ranking in early versions. | B15 |
| D12 | Do not rely on local hooks as authoritative; repeat critical gates in CI. | Hooks and local gates | Hooks can be skipped or misconfigured. | CI is the merge authority. | B8, B9 |
| D13 | Require every blocking gate to define risk, command, remediation, and false-green risks. | Gate matrix | Makes gates agent-operable rather than vague red lights. | Agents perform better with exact command contracts. | B9, B10 |
| D14 | Use provider-neutral command shapes and include GitHub Actions examples. | CI workflow design | Keeps protocol portable while making it implementable. | GitHub Actions is concrete enough for examples but not inherent to the product. | B13 |
| D15 | Promote expensive gates from advisory to blocking by phase. | Phased adoption plan | Avoids paralyzing a greenfield project while quality surface is still stabilizing. | Gates need tuning before becoming mandatory. | B10 |
| D16 | Block `.gitignore` mutation regression with an AgentBrain-specific test. | G47 | Preserves the product boundary established earlier. | Commands that touch project files can be tested. | B7 |
| D17 | Add privacy/secret gates for captured artifacts and diagnostics. | Security/privacy sections, G23, G51 | AgentBrain could otherwise capture sensitive data into a remote-capable brain. | Static deny/content tests plus secret scanning reduce risk. | B8, B12 |
| D18 | Require workflow lint and minimal token permissions for CI changes. | G44, G45 | CI itself is part of the trusted path and can become overprivileged. | Static workflow analysis and manual policy review catch common mistakes. | B13 |
| D19 | Keep release provenance/signing as blocking only for public release maturity. | Release gates | Early internal builds can move faster; public distribution needs stronger guarantees. | Phased release maturity is acceptable. | B14 |
| D20 | Use structured JSON output for gate diagnostics. | Agent-facing UX requirements | Agents can consume structured results more reliably than prose. | Hook/CI wrappers can emit both human and JSON output. | B6, B9 |
| D21 | Add dependency policy requiring a reason for new modules. | Dependency policy | Prevents agents from adding convenience dependencies that expand risk. | PR templates or gate reports can capture the reason. | B10, B12 |
| D22 | Treat architecture gate changes as design-significant changes. | Architecture-boundary checks | Boundary allowlists can be abused to silence erosion. | Allowlist changes are rare and reviewed. | B3, B18 |
| D23 | Use nightly fuzz/race/benchmark campaigns for depth beyond PR latency. | Nightly workflow, G29, G38 | Expensive checks improve confidence but should not slow every PR. | Nightly failures can be triaged without blocking all development at first. | B11, B17 |
| D24 | Require release checklist output as an artifact. | Release gates, G55 | Human release steps need auditable evidence. | A generated JSON/Markdown checklist is enough for v1. | B14 |
| D25 | Validate docs/examples with generated or tested snippets. | Documentation gates | Agent-facing docs rot quickly when CLI changes. | Some snippets can be generated from CLI help or tests. | B6, B9 |
| D26 | Add `tools/devgate` as a thin gate wrapper that emits stable JSON reports. | Gate wrapper and report schema | Local hooks, CI, and agents need the same diagnostics without hiding individual commands. | Wrapper stays orchestration-only and fails closed when commands are missing. | B6, B9, B10 |
| D27 | Store gate artifacts under `.artifacts/gates` and upload them in CI on failure. | Gate wrapper and CI workflow | Debuggable failures matter for agents and humans reviewing CI. | Artifacts are build outputs and not repo-owned source files. | B9, B10 |
| D28 | Add PR quality evidence fields for agent-driven changes. | Pull request and agent handoff protocol | Reviewers need to know what the agent actually ran and what was skipped. | CI remains the authority; PR text is context and triage metadata. | B9, B10, B18 |
| D29 | Configure branch protection around named CI checks rather than relying on convention. | Branch protection and merge policy | Required checks make the protocol enforceable for humans and agents. | The hosted repo supports required checks or equivalent merge policies. | B9, B10, B13 |
| D30 | Assign each gate family to one owned file/component area. | Quality gate ownership map | Prevents quality logic from scattering across Make, CI, hooks, and scripts. | Owners can keep command names stable while implementation evolves. | B1, B9, B10 |

## Compression review

| review id | decision id | trigger | finding | action | design update required |
| --- | --- | --- | --- | --- | --- |
| C1 | B1 | The design itself must follow a quality workflow. | A plain checklist would omit durable evidence required by the workflow template. | keep | Baseline, ledger, compression, validation, and audit sections are included. |
| C2 | B2 | The target is a Go CLI, not a filesystem layer. | Filesystem-layer gates would overfit a rejected product architecture. | keep | Protocol focuses on Go packages, Git/filesystem edges, and CLI artifacts. |
| C3 | B3 | Architecture can erode under agent edits. | Relying on code review alone would add repeated human policing. | rewrite | Add `tools/archcheck` as a blocking automated boundary gate. |
| C4 | B4 | Durable transaction safety is central. | Ordinary unit tests are too narrow for phase-order and crash-window bugs. | split | Separate transaction invariant, integration, and recovery gates. |
| C5 | B5 | Review receipts are admission-based by default. | Content-hash gate would reintroduce unwanted change-level review. | keep | Receipt tests focus on path admission and loop prevention; strict mode is optional. |
| C6 | B6 | Hook output is the stable diagnosis channel. | Exit-code-only gates would be opaque to agents. | rewrite | Add UX golden and JSON schema gates. |
| C7 | B7 | `.gitignore` is not cleanup. | No general Go gate catches this product regression. | rewrite | Add AgentBrain-specific no-`.gitignore` mutation gate. |
| C8 | B8 | Brain repo can become remote-backed. | Generic secret scan is not enough for capture/diagnostic privacy. | split | Add secret scanning plus AgentBrain denied-content tests. |
| C9 | B9 | Agent-driven work needs remediation commands. | Traditional CI failures often lack actionable agent instructions. | rewrite | Every gate row includes remediation guidance and false-green risks. |
| C10 | B10 | Required surface is broad. | A single `make test` would be too narrow. | rewrite | Layered gate model covers local, hooks, PR, nightly, and release. |
| C11 | B11 | Go-native tools exist. | Replacing built-in gates with third-party-only tooling would be brittle. | keep | Protocol uses built-in tools as first-class checks. |
| C12 | B12 | Go vulnerability checking is specialized. | Generic dependency scanners alone would be noisier for Go. | keep | `govulncheck` is the main Go vulnerability gate. |
| C13 | B13 | CI examples need current setup behavior. | Hard-coding global Go versions would drift. | rewrite | CI examples use `go-version-file: go.mod` and pinned action versions. |
| C14 | B14 | Release tooling needs history. | Shallow checkout can break release metadata. | keep | Release workflow uses `fetch-depth: 0`. |
| C15 | B15 | Search is rebuildable. | Making all search ranking gates blocking early would distract from capture correctness. | keep | Search rebuildability is blocking; ranking quality is advisory until product-critical. |
| C16 | B16 | Cross-platform behavior matters. | Linux-only gates would produce false confidence. | rewrite | Matrix includes Ubuntu, macOS, and Windows. |
| C17 | B17 | Recovery is a core risk. | Recovery tests cannot be relegated to manual QA. | rewrite | Recovery gates are blocking for transaction changes and releases. |
| C18 | B18 | Agent edits can corrode architecture. | Style guides alone are insufficient. | keep | Architecture boundary checks are blocking. |
| C19 | D1 | Too many scopes could confuse users. | The scopes are necessary but must be mapped to concrete commands. | keep | Makefile and CI sections map each scope to commands. |
| C20 | D2 | Makefiles can hide logic. | Putting logic directly in Make would reduce portability. | split | Make is a registry; scripts/Go tools own logic. |
| C21 | D3 | Tool pinning can be overbuilt early. | Ambient tools create false-green failures between agents and CI. | keep | Tool install/check scripts are included from phase 0. |
| C22 | D4 | Third-party linters are useful. | Built-in tools are not enough, but they should remain the base. | keep | Protocol layers golangci-lint/staticcheck after Go-native gates. |
| C23 | D5 | Architecture check can be brittle. | A brittle grep tool would create noisy failures. | rewrite | Design specifies Go package-aware `tools/archcheck`. |
| C24 | D6 | Recovery gates may be slow. | Slow does not justify removing them; stage by change scope and nightly. | split | Blocking for affected packages and release, nightly for deep sweep. |
| C25 | D7 | Golden tests can bless bad UX. | Golden updates require review and JSON schema checks. | keep | UX gates include false-green warnings. |
| C26 | D8 | Security scans can be noisy. | Noisy gates should be phased, but critical findings still block release. | keep | Security gates are staged by severity and maturity. |
| C27 | D9 | Release gates are heavy. | Public binaries need more evidence than PRs. | keep | Release gates are stricter than PR gates. |
| C28 | D10 | Matrix tests increase CI cost. | OS behavior is a product risk for AgentBrain. | keep | Matrix is blocking for PR full/release. |
| C29 | D11 | Search quality can matter later. | Rebuildability and correctness are separate from ranking. | split | Rebuild tests block; semantic/ranking quality remains a later extension. |
| C30 | D12 | Local hooks can be bypassed. | CI must repeat critical gates. | keep | CI is authoritative. |
| C31 | D13 | Gate table may become large. | The user explicitly requested per-gate risk/remediation/false-green detail. | keep | Matrix remains comprehensive. |
| C32 | D14 | GitHub Actions examples could imply vendor lock-in. | Concrete examples are useful if command shapes remain provider-neutral. | keep | The commands are portable and GitHub is example CI. |
| C33 | D15 | Advisory gates can be ignored. | Phased promotion gives a path to blocking after tuning. | keep | Adoption plan includes promotion stages. |
| C34 | D16 | Product-specific gates might clutter a generic protocol. | The request is for a project like AgentBrain, so product-specific gates are warranted. | keep | AgentBrain-specific gates are included but clearly labeled. |
| C35 | D17 | Secret scanning can miss custom secrets. | Pair scanner with deny/redaction package tests. | merge | Security/privacy section combines general and AgentBrain-specific gates. |
| C36 | D18 | CI security can be overlooked. | Workflow permissions are part of the trusted system. | keep | Workflow lint and token permission gates included. |
| C37 | D19 | Signing/provenance can slow early development. | Public release maturity is the right blocking boundary. | keep | Phased release maturity noted. |
| C38 | D20 | JSON diagnostics require maintenance. | Agents need stable structured output. | keep | JSON schema gate included. |
| C39 | D21 | Dependency rationale may be manual. | Manual note is acceptable because new dependencies are rare and high-impact. | keep | Dependency policy and remediation guidance included. |
| C40 | D22 | Architecture allowlists can sprawl. | Treat allowlist changes as design-significant. | keep | Boundary check changes require review. |
| C41 | D23 | Nightly failures may be ignored. | Nightly is advisory early but tracked and promotable. | keep | Phased plan names promotion path. |
| C42 | D24 | Release checklist can become ritual. | Tie it to generated artifacts and gate evidence. | keep | Checklist output is an artifact. |
| C43 | D25 | Doc tests can be expensive. | Start with generated help and selected snippets. | keep | Documentation gate is advisory early and release-blocking later. |
| C44 | D26 | Adding a wrapper can duplicate Make. | Wrapper owns reports/timing/remediation, while Make remains the command registry. | split | Gate wrapper section limits ownership and requires direct command availability. |
| C45 | D27 | CI artifacts can become noise. | Gate reports are useful only when tied to failed or release workflows. | keep | CI should upload reports on failure and release, not every trivial local run. |
| C46 | D28 | PR templates can become checkbox theater. | CI remains authoritative, while PR evidence documents intent and skipped gates. | keep | PR protocol section explicitly warns about false-green checkbox risk. |
| C47 | D29 | CI workflows can exist without being required. | Branch protection must bind the quality protocol to merge permissions. | keep | Branch protection section names required checks and false-green risks. |
| C48 | D30 | Gate logic can scatter across command surfaces. | Ownership map makes Make a registry, scripts OS adapters, and Go tools policy owners. | keep | Quality gate ownership map added before repo structure. |

All `rewrite`, `split`, and `merge` actions above are reflected in the final gate model, Makefile design, architecture checks, transaction/recovery gates, and security/privacy sections.

## Iterative design loop summary

### Iteration 1: Scope and evidence

| question | durable answer |
| --- | --- |
| Which baseline decision most shapes the protocol? | B2 and B3: AgentBrain is a Go CLI with isolated Git/filesystem edges, so gates must protect package boundaries rather than filesystem virtualization. |
| What must be blocking early? | Format, module hygiene, compile/test, vet, architecture boundaries, and transaction invariant tests. |
| What can be advisory first? | Coverage thresholds, long fuzz campaigns, Scorecard, benchmark budgets, and semantic search quality. |
| What evidence is unavailable? | A real implementation repo and its actual CI/hook files. The design therefore uses explicit assumptions and user-side validation requirements. |
| What is the primary agent-specific quality risk? | Agents can apply locally plausible fixes that bypass architecture ownership, so archcheck and UX remediation gates are essential. |

### Iteration 2: Gate staging and commands

| question | durable answer |
| --- | --- |
| How should gates avoid becoming too slow? | Stage gates by local/pre-commit/PR/nightly/release, with fast commands repeated in CI. |
| How does B6 affect gate design? | Hook and gate messages are product contracts, so UX golden and JSON schema gates are blocking. |
| Which command interface should agents use? | `make verify-fast`, `make verify`, `make verify-ci`, `make security`, and structured JSON from gate wrappers. |
| What commands are provider-neutral? | Go, Make, scripts, and tool commands are provider-neutral; GitHub Actions examples simply run those commands. |
| What needs PowerShell support? | Tool installation, mod-clean checks, and verify wrappers used on Windows. |

### Iteration 3: Safety and recovery

| question | durable answer |
| --- | --- |
| How does B4 alter tests? | Two-phase capture requires unit invariants, integration Git/fs tests, and phase-fault recovery tests. |
| What false green is most dangerous? | A passing unit suite that never simulates interruption between brain commit and cleanup. |
| How do gates handle secrets? | Deny/redaction tests and secret scans block before remote-capable artifacts are produced. |
| What is the architecture gate remediation pattern? | Move side effects into owned packages; do not add broad allowlist exceptions. |
| How do release gates differ from PR gates? | Release requires artifact integrity, SBOM, signing/provenance, and rollback evidence. |

### Iteration 4: Compression and adoption

| question | durable answer |
| --- | --- |
| Did the design add redundant paths? | Make is only a registry; core logic belongs in Go tools/scripts reused by local and CI. |
| Were broad gates split properly? | Security is split into vulnerability, secret, CodeQL, dependency, SBOM, and privacy gates. |
| Were slow gates staged? | Fuzz, benchmarks, Scorecard, and deep recovery have nightly/release scopes. |
| Are every gate's risks and false greens documented? | Yes, the gate matrix includes a row for each gate. |
| What remains for user-side validation? | Real macOS/Windows/Linux projects, CI provider behavior, installed Git versions, and release channel smoke tests. |

## Rejected alternatives

| alternative | reason rejected |
| --- | --- |
| Single `make test` quality gate | Too narrow; misses formatting, architecture, security, recovery, cross-platform, and release risks. |
| Put all checks in pre-commit | Too slow and brittle for agent-driven iteration; expensive gates belong in PR/nightly/release stages. |
| Rely on code review for architecture | Agent-driven development needs mechanical boundaries before review. |
| Use only golangci-lint for static analysis | It is useful, but Go-native `vet`, custom archcheck, security scanners, and product-specific tests cover different risks. |
| Make CodeQL the main local security gate | It is CI-oriented and heavier than local Go/security checks; use it in CI alongside govulncheck and secret scanning. |
| Require public-release signing from day one | Good goal, but early internal iteration should not be blocked by distribution infrastructure; make it release-maturity blocking. |
| Make coverage percentage the main quality metric | Coverage can be gamed and does not prove transaction/recovery safety; use targeted test taxonomy. |
| Hide quality failures behind generic CI summaries | Agents need exact remediation and structured diagnostics. |

## Validation plan for future implementation

### Required local validation

```bash
make setup
make fmt-check
make mod-tidy-check
make vet
make lint-fast
make test
make archcheck
make verify
```

### Required CI validation

```bash
make verify-ci
make test-race
make security
make release-snapshot
```

### Required release validation

```bash
make verify-ci
make release-check
goreleaser release --snapshot --clean
govulncheck ./...
gitleaks detect --source . --no-git --redact
```

### Required user-side validation beyond this sandbox

- Run the full CI matrix on real `ubuntu-latest`, `macos-latest`, and `windows-latest` runners.
- Validate hook shims with Git for Windows, macOS system Git, and common Linux Git versions.
- Validate Make/PowerShell script parity.
- Validate release archives on each OS by installing and running `agentbrain version --json`.
- Validate secret scanning and CodeQL in the actual repository because provider settings affect results.
- Validate GoReleaser publishing with test tags before public release.

## Implementation sequence

1. Add repo skeleton, Makefile, scripts, `.golangci.yml`, `tools/tools.go`, and `go.mod` toolchain directive.
2. Add `make setup`, `fmt-check`, `mod-tidy-check`, `vet`, `test`, and `verify-fast`.
3. Add GitHub Actions `ci.yml` fast job.
4. Add package ownership document and `tools/archcheck` with initial side-effect rules.
5. Add transaction invariant tests and recovery fault-injection harness.
6. Add integration temp-repo tests for Git/candidate/hook behavior.
7. Add UX golden and JSON schema tests for agent-facing messages.
8. Add `golangci-lint`, staticcheck, and lint config rules.
9. Add govulncheck and gitleaks gates.
10. Add full OS matrix with PowerShell path support.
11. Add nightly fuzz/race/benchmark workflow.
12. Add CodeQL and Scorecard workflows.
13. Add GoReleaser snapshot and release config.
14. Add SBOM, checksums, signing/provenance, and release checklist artifacts.
15. Promote advisory gates to blocking after two weeks of stable low-noise results or before first public release.

## Resolved choices and later extension points

Resolved for V1 quality protocol:

- Makefile plus scripts are the command surface.
- Go-native gates are first-class and run before third-party gates.
- Architecture boundary checks are custom Go tools.
- Critical gates repeat in CI because local hooks can be bypassed.
- Recovery and transaction gates are blocking for affected changes and releases.
- Agent-facing remediation and JSON diagnostics are part of the test surface.
- Release gates include artifact integrity and security evidence.

Later extensions:

- SLSA provenance level targets.
- Hermetic build containers.
- More advanced mutation testing.
- OSS-Fuzz integration for selected packages.
- Cross-shell hook framework packages for Homebrew/Scoop installers.
- Dashboard that trends nightly fuzz/race/benchmark results.

## Completion audit

- Target design doc: `/mnt/data/golang-dev-project-quality-gate-protocol.md`.
- Minimum effort floor requested: 10 minutes.
- Start time recorded with `date`: 2026-05-28T22:12:21Z.
- Uploaded workflow/context files inspected.
- Existing AgentBrain system design inspected.
- Disposable Go module probe validated command shapes for `go vet`, `go test`, compile-only `go test -run`, race detector, and fuzz smoke in this sandbox.
- No mounted target implementation repo was found in `/mnt/data`.
- No source/runtime code was edited.
- Baseline design inventory completed.
- Proposed design decision ledger completed.
- Compression review completed.
- Every `rewrite`, `split`, and `merge` compression action is reflected in the final protocol.
- User-side validation required for real CI, OS matrix, hooks, provider settings, and release channels.
