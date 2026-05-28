# Response

Done — design doc generated here:

[Download the AgentBrain system design doc](sandbox:/mnt/data/design-agentbrain-system.md)

I used the uploaded workflow template as the design-process requirements, plus the prior pasted alternative-output context to preserve the “not gitignore-shaped” product boundary.  

Key decisions captured:

* AgentBrain is a normal cross-platform Go CLI, not ShadowFS/FUSE/OverlayFS.
* Files already in `HEAD` are durable by default.
* Newly staged files are still candidates, so `git add .` cannot bypass cleanup.
* Precedence is: `HEAD durable` → `deny` → `hard_capture` → `review` → `soft_capture` → `ignore`.
* Review is admission-based by default, not content-hash/change-level review.
* Capture is two-phase: copy/hash/manifest/brain commit/verify, then remove from project.
* One central git-backed brain repo stores all project artifacts.
* Search indexes are rebuildable derived state, not source of truth.
* Hook behavior, config parser, capture transaction, review receipts, brain layout, search/restore, recovery, and validation gates are all designed.

Validation run:

* `test -f /mnt/data/design-agentbrain-system.md`
* `rg` check for required sections
* unresolved marker scan
* sandbox repo probe
* temporary Git probes validating staged-addition detection and ignored hard-capture behavior

Elapsed time:

* Start: `2026-05-28T15:22:38Z`
* Final validation: `2026-05-28T15:38:11Z`
* Elapsed: 933 seconds, about 15.55 minutes
* Minimum 15-minute floor met.

Git status caveat: no mounted user project repo was available, so real project tracked/ignored status was not verified. The doc records this explicitly and includes a user-side validation checklist.
