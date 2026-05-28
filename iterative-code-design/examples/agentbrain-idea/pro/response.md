# Response

Done — I created the comprehensive Go/binary-oriented AgentBrain system design doc here:

[Download the AgentBrain system design doc](sandbox:/mnt/data/design-agentbrain-system.md)

I grounded it in your uploaded iterative design workflow template and the earlier scoped AgentBrain context.  

## Key design decisions

* AgentBrain is a **clean cross-platform Go CLI/binary**, not a filesystem layer.
* No FUSE, OverlayFS, shadow worktree, sandbox, or all-write interception.
* Existing project `HEAD` files are automatically durable.
* Newly staged files are still candidates, so `git add .` cannot bypass cleanup.
* `.gitignore` is never used as the cleanup mechanism.
* Project config is `.agentbrain.yml`, not `.agentfskeep`.
* Review defaults to **path admission**, not content-hash/change-level review.
* Hard-capture conventions like `*-debug.*`, logs, traces, screenshots, and repro files outrank review globs.
* Capture is two-phase: copy, hash, manifest, brain commit, verify, then cleanup.
* Review receipts live under the project Git common dir, never in the worktree.
* One central brain repo stores project-labeled captures.
* Search/indexing are rebuildable and separate from capture correctness.
* Hook output/JSON is the authoritative agent-readable diagnosis because `git commit` may collapse hook exit codes.
* Cross-platform concerns are isolated under `internal/platform`.

## Components designed

The doc covers:

* Hook design
* Config parser
* Candidate enumeration
* Classifier
* Capture transaction
* Review receipts
* Agent review adapter
* Brain repo layout
* Restore/show/recent behavior
* Search/indexing
* Security/deny rules
* Diagnostics
* Locking/concurrency
* Cross-platform path/hook behavior
* Go package/file ownership
* Validation plan and implementation sequence

## Baseline and compression work

* Baseline decisions reviewed: **20**
* Proposed design decisions: **35**
* Compression review rows: **55**
* Unresolved architecture decisions: **none blocking V1**
* Compression actions applied included rewrites/splits/merges around:

  * HEAD durability replacing keep-lists
  * `.agentbrain.yml` replacing reverse-ignore framing
  * targeted scans supplementing Git status
  * admission review splitting from strict content review
  * hook mutation exiting retry-required by default
  * capture deletion centralized in the transaction engine

## Files/docs/context inspected

* `/mnt/data/Pasted markdown(4).md`
* `/mnt/data/Pasted markdown.md`
* `/mnt/data/Pasted markdown(1).md`
* `/mnt/data` repo/project guidance probes

The earlier reusable design template was also inspected for continuity with the previous design-doc workflow. 

## Validation/checks run

Validated the final artifact with:

```bash
test -f /mnt/data/design-agentbrain-system.md
rg -n 'TODO|TBD|FIXME|placeholder' /mnt/data/design-agentbrain-system.md
rg -n 'Baseline design inventory|Proposed design decision ledger|Compression review' /mnt/data/design-agentbrain-system.md
sha256sum /mnt/data/design-agentbrain-system.md
wc -l -w -c /mnt/data/design-agentbrain-system.md
```

I also ran structural checks for:

* duplicate baseline/design/compression IDs
* missing compression coverage
* code fence balance
* required section presence
* semantic requirement trace
* Git candidate-enumeration probes
* hook shim chaining probe
* partial staged file probe
* ignored log visibility probe
* unborn `HEAD` probe
* weird path/NUL parsing probe

Final artifact stats:

```txt
1969 lines
13798 words
97526 bytes
SHA-256: 5a1e65257038d32814f722c31bac86aa3757161dca0ccb14d05351b1f7301413
```

## Elapsed time

* Start: `2026-05-28T15:54:26Z`
* End: `2026-05-28T16:17:04Z`
* Elapsed material design time: `1358 seconds`
* Minimum floor requested: `21 minutes`
* Floor met: yes

## Git tracked/ignored status

Git tracked/ignored policy for the design doc could not be verified because `/mnt/data` is not a Git repository in this sandbox. The validation command returned:

```txt
fatal: not a git repository
```

## User-side validation still required

The doc flags the remaining validation that needs your real environments: macOS, Windows Git for Windows, Linux, existing hook frameworks, large repos/monorepos, and your actual capture/review naming conventions.
