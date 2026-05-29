---
description: Convert a code design doc into a concrete implementation goal with completion story, proof plan, and blocker policy
aliases: design-doc-goal,goal-from-design-doc,goal-from-doc,doc-to-goal
usage: /goal design-goal-from-doc --doc <design-doc-path> -- optional implementation constraints, target milestone, or owner preferences
examples: /goal design-doc-goal --doc .ai/docs/design-agentbrain-system-integrated.md -- Design an AgentBrain V1 implementation goal; /goal goal-from-doc --doc .ai/docs/design-agentbrain-system-pro.md -- Focus only on MVP CLI + capture transaction
allow_commands: true
command_timeout_ms: 10000
command_output_limit: 30000
---
Design a concrete pi-goal from the supplied code design document. Do not implement the design unless the user explicitly asks for implementation; this goal is about deriving the right implementation goal and completion story from the design doc.

<design_goal_request>
  <design_doc>{{doc}}</design_doc>
  <additional_context>{{args}}</additional_context>
</design_goal_request>

## Resolved design-doc context

Use this rendered context as a starting point only. If `design_doc_status` is `unresolved`, stop before designing the goal and ask exactly one focused clarification that names the missing path. If resolved, read the full design doc directly before finalizing the goal design.

```toon
!`PI_GOAL_DESIGN_DOC=$(cat <<'PI_GOAL_DESIGN_DOC'
{{doc}}
PI_GOAL_DESIGN_DOC
)
PI_GOAL_DESIGN_CONTEXT=$(cat <<'PI_GOAL_DESIGN_CONTEXT'
{{args}}
PI_GOAL_DESIGN_CONTEXT
)
export PI_GOAL_DESIGN_DOC PI_GOAL_DESIGN_CONTEXT
python3 - <<'PY'
import os
from pathlib import Path

repo = Path.cwd()
raw = os.environ.get("PI_GOAL_DESIGN_DOC", "").strip()
context = os.environ.get("PI_GOAL_DESIGN_CONTEXT", "").strip()
path = Path(raw)
if not raw:
    print("design_doc_status: unresolved")
    print(f"repo_path: {repo}")
    print("blocker: --doc is required")
    raise SystemExit(0)
if not path.is_absolute():
    path = repo / path
if not path.exists() or not path.is_file():
    print("design_doc_status: unresolved")
    print(f"repo_path: {repo}")
    print(f"design_doc_input: {raw}")
    print(f"resolved_path: {path}")
    print("blocker: design doc path does not exist or is not a file")
    print("nearby_docs:")
    for candidate in sorted((repo / ".ai" / "docs").glob("*.md"))[:80] if (repo / ".ai" / "docs").exists() else []:
        print(f"  - {candidate.relative_to(repo)}")
    raise SystemExit(0)
text = path.read_text(errors="replace")
try:
    rel = path.resolve().relative_to(repo)
except ValueError:
    rel = path.resolve()
headings = []
for index, line in enumerate(text.splitlines(), 1):
    if line.startswith("#"):
        stripped = line.strip()
        level = len(stripped) - len(stripped.lstrip("#"))
        if 1 <= level <= 3:
            headings.append((index, stripped))
print("design_doc_status: resolved")
print(f"repo_path: {repo}")
print(f"design_doc_path: {rel}")
print(f"design_doc_lines: {len(text.splitlines())}")
print(f"design_doc_bytes: {len(text.encode('utf-8'))}")
print(f"additional_context_chars: {len(context)}")
print("heading_inventory:")
for line_no, heading in headings[:120]:
    safe_heading = heading.replace('"', '\\"')
    print(f"  - line={line_no} heading=\"{safe_heading}\"")
if len(headings) > 120:
    print(f"  - truncated_remaining_headings={len(headings) - 120}")
print("ready_to_run_commands:")
print("  read_design_doc: read " + str(rel))
print("  git_status: git status --short --untracked-files=all")
PY`
```

## Core task

Read the design doc fully and convert it into a goal completion story that is specific enough for a future implementation agent to execute without re-deciding the product boundary, major architecture, proof strategy, or completion criteria.

A good goal completion story for a code design doc answers:

1. **Outcome:** What user-visible capability exists when the goal is complete?
2. **Invariant:** What core product or safety invariant must remain true throughout implementation?
3. **Scope boundary:** Which parts of the design are in this goal, and which are explicitly out of scope or later extension points?
4. **Deliverables:** What files, commands, APIs, config, docs, tests, migrations, or runtime surfaces should exist or change?
5. **Milestones:** What phased sequence gets from current repo state to done without taking unsafe shortcuts?
6. **Acceptance criteria:** What observable conditions make the goal complete, not merely started?
7. **Proof story:** Which validation commands, deterministic probes, integration tests, live checks, or manual inspections prove the acceptance criteria?
8. **False-green defenses:** What weak evidence could look successful while the design is actually not implemented or unsafe?
9. **Blocker policy:** What questions require explicit user input, and what minor/recoverable failures have a bounded retry or fallback path?
10. **Handoff clarity:** What exact final objective could be used as a pi-goal or queued goal after this design step?

## Required workflow

### 1. Protocol and project grounding

- Read any project guidance files that apply, starting with `AGENTS.md` when present.
- Read the supplied design doc completely. Do not rely only on the rendered heading inventory.
- Inspect current repo structure enough to understand whether the design doc maps to existing code, a greenfield implementation, or a mixed situation.
- If the design doc references other canonical docs, issue docs, or related design artifacts that appear necessary to understand scope, read those targeted documents too.
- Do not invent implementation facts. Mark assumptions explicitly when the repo does not yet contain implementation code.

### 2. Extract the design into a goal-shaping map

Create a concise internal map from the design doc with these sections:

- `intent_and_problem`: user problem, target product capability, and primary invariant.
- `v1_scope`: V1 decisions, must-have components, and excluded alternatives.
- `implementation_surfaces`: likely files/modules/packages/commands/configs/scripts/tests to create or modify; use bounded descriptions if exact files do not exist yet.
- `data_and_state`: schemas, persisted state, transactions, migrations, indexes, and recovery expectations.
- `runtime_and_workflow`: user lifecycle, command flow, hooks/background behavior, queue/goal behavior, or live runtime behavior.
- `security_privacy_safety`: deny rules, destructive-operation guards, remote/network risks, secret/data exposure risks, and rollback/recovery rules.
- `validation_and_proof`: tests, probes, gates, live checks, cross-platform checks, and acceptance evidence named by the doc.
- `risks_and_open_questions`: unresolved decisions, calibration questions, or implementation risks that could change the goal boundary.

### 3. Decide the goal shape

Choose one goal shape and justify it:

- `implementation_goal`: build the V1 or named slice from the design doc.
- `implementation_ready_goal`: produce exact patch plan/proof plan first, without patching.
- `prototype_goal`: build a narrow proof-of-concept that validates the riskiest design assumption.
- `review_goal`: audit and harden an existing implementation against the design doc.
- `split_required`: the design is too broad for one goal; propose a goal stack with ordered child goals.

Prefer a single coherent goal only when the completion story can remain testable and bounded. If the design doc is broad, split by safety-critical milestones rather than by arbitrary component list.

### 4. Build the completion story

Draft the goal as if it may become a persistent pi-goal objective. It must include:

- **Title** — short and outcome-oriented.
- **Source design doc** — exact path and any related docs read.
- **Goal objective** — one paragraph stating the outcome and boundary.
- **Completion story** — narrative of what done looks like from user, repo, and validation perspectives.
- **In scope / out of scope** — explicit bullets.
- **Milestones** — ordered phases with proof after major phases.
- **Acceptance criteria** — checkable bullets, not vague quality wishes.
- **Required proofs** — commands/probes/checks with pass conditions. Use TOON when useful; keep rows single-line and quote strings.
- **False-green risks** — at least five design-specific risks and the proof that catches each one.
- **Blockers / escalation rules** — exactly what requires user decision; use bounded recovery for minor failures before escalating.
- **Suggested pi-goal objective** — a copyable final objective that could be passed to `create_goal` or queued as a goal.

### 5. Quality bar for code-design-doc-derived goals

A design-doc-derived implementation goal is not good enough if it only says "implement the design." It must preserve the design's reasoning:

- It must carry forward rejected alternatives and non-goals so scope does not creep back.
- It must distinguish product behavior from implementation mechanics.
- It must name transaction/loss/safety boundaries before destructive file or state changes.
- It must define what is durable state versus rebuildable/cache state when the design includes persistence.
- It must specify how to prove the hook/CLI/runtime/user workflow, not only unit-test helper functions.
- It must include cross-platform or environment proof if the design depends on platform behavior.
- It must state how to handle partially completed work, retries, recovery, stale state, and cleanup when applicable.
- It must avoid unbounded "do everything" goals by splitting or staging broad designs.

## Output requirements

Unless the user explicitly requested an output file in the trailing context, do not create a new repo-tracked artifact for the designed goal. Put the designed goal in the final response.

If the user did request a repo artifact path, write the designed goal there and report the path. Do not overwrite an existing durable artifact without first confirming that overwrite is intended.

Final response must include:

- selected goal shape;
- source docs read;
- the completion story summary;
- acceptance criteria and required proofs;
- blockers or open questions, if any;
- a copyable suggested pi-goal objective.

## Completion standard

This goal is complete only when the design doc has been read, the project context has been inspected, a goal shape has been chosen and justified, and the final output contains a specific, bounded, proof-backed goal completion story that can drive implementation without re-opening the design's major architectural decisions.
