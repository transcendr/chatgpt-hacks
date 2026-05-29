# Prompt

## Workflow

First I had a conversation with ChatGPT about an idea for a tool that I had in mind and I used this workflow to generate a system design doc for it. See this example [here](../../agentbrain-idea/pro/).

## Prompt

Pasted the prompt from [iterative code design](../../prompt.md) into the chat input which adds it as a separate pasted attachment.

## Argument intake (pasted these as text into the chat input)

title: golang dev project quality gate protocol 

target_design_doc: /mnt/data/golang-dev-project-quality-gate-protocol.md 

minimum_effort_floor_minutes: 10 

context: Design an implementation-ready quality-gate protocol for a greenfield Go project like AgentBrain: cross-platform CLI, Git/filesystem integration, durable state/transactions, recovery behavior, and agent-facing UX. Focus on preserving architectural and code quality during agent-driven development. Include tooling, scripts, Makefile targets, CI jobs, hooks, static analysis, tests, security checks, dependency checks, architecture-boundary checks, cross-platform validation, and release gates. For every gate, explain the risk it catches, when it runs, exact command shape, blocking/advisory status, agent remediation guidance, and false-green risks. Produce a comprehensive design doc with goals/non-goals, recommended toolchain, repo structure, local workflow, CI workflow, test taxonomy, security/privacy checks, phased adoption plan, rejected alternatives, and validation plan.

## Result

Worked for about 10m 36s and produced [this design doc](./result.md) as a single markdown file.
