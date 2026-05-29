# Iterative Code Design Workflow

## Purpose

This repository-level prompt defines an iterative/looping **design-first** workflow for ChatGPT-based chat sessions in either thinking or pro modes: for before any code changes, to gather context, research, make explicit architectural decisions, and produce an implementation-ready code design document.

## Recommended Settings

- Recommended Mode: `thinking (heavy)` or `pro (extended)` - or the highest level of model and compute your account has access to
- Incompatible modes: `instant` cannot be used with this workflow

- Default minimum effort floor: at least `15` minutes

## Usage

- Paste the [prompt template](prompt.md) into ChatGPT such that it appears as a separate pasted attachment.
- Provide optional request arguments (`title`, `target_design_doc`, `minimum_effort_floor_minutes`, `context`) directly as text in the prompt input box in structured form.

For example:

```
title: AgentBrain system 

target_design_doc: /mnt/data/design-agentbrain-system.md 

minimum_effort_floor_minutes: 15

context: Design the hook, config parser, capture transaction, review receipt, any other needed component, and brain repo layout and build a comprehensive code design doc for this system and its components/tools/scripts/etc based on everything for the AgentBrain system we discussed. Design it as a clean, cross-platform (macOS/windows/linux) go application / binary (CLI).
```


- Press send.

## Recommended Workflow

### 1. Prime workflow with initial context (conversation)

First, have a conversation with ChatGPT about your idea for a tool, app, or whatever you have in mind.  The important part here is that you get the discussion to a point where the iterative code design workflow can leverage your chat context to understand decisions, requirements, and any constraints at a high-level, however you may get as detailed as you need.

**Pro tip:** Use the "interview me about this idea until there are no remaining open design forks" prompt if you really want to go deep and get the very best results out of the subsequent iterative code design workflow.

### 2. Kick off the iterative code design workflow

- Follow the usage instructions above to kick off the workflow - that's it!

### 3. What to expect

- ChatGPT should work for a **minimum** of the minimum effort time floor you provided as an intake argument. That said, I have not tested its limits, but longer is not always better. Somewhere between 15 and 30 minutes is a good choice depending on the potential complexity of your idea.

- Once completed, it will provide a normal response with the code design document as a clickable/downloadable link in the chat history. See the examples below for real-world outputs.

- The code design document will be a single markdown file and is typically very long and detailed, most times it's 2000 lines or more.

## Examples

| Example | Mode | What it demonstrates | Prompt / response / result |
| --- | --- | --- | --- |
| `agentbrain-idea` | `thinking-heavy` | End-to-end system design for a cross-platform Go CLI with Git/filesystem integration, capture transactions, review receipts, and a durable brain repo. | [`prompt`](./examples/agentbrain-idea/thinking-heavy/prompt.md) / [`response`](./examples/agentbrain-idea/thinking-heavy/response.md) / [`result`](./examples/agentbrain-idea/thinking-heavy/result.md) |
| `agentbrain-idea` | `pro` | Same design target run through Pro/extended mode for comparison against the thinking-heavy output. | [`prompt`](./examples/agentbrain-idea/pro/prompt.md) / [`response`](./examples/agentbrain-idea/pro/response.md) / [`result`](./examples/agentbrain-idea/pro/result.md) |
| `golangapp-qa-design` | `thinking-heavy` | Quality-gate protocol for a greenfield Go CLI project, including local gates, CI, hooks, static analysis, security checks, dependency checks, architecture-boundary checks, cross-platform validation, and release gates. | [`prompt`](./examples/golangapp-qa-design/thinking-heavy/prompt.md) / [`response`](./examples/golangapp-qa-design/thinking-heavy/response.md) / [`result`](./examples/golangapp-qa-design/thinking-heavy/result.md) |

Each example may also include a `thinking.md` transcript when available, which is useful for comparing how the workflow behaved across modes and requests.

## Next Steps

- Review the code design document or have your agent do so.  

- If all good, you can pass it directly to a local agent (whatever you use - Codex recommended) or even back into ChatGPT thinking or Pro to have the code (or at least the base of it) generated.

- If you want to go even deeper, pass the workflow prompt back into the same ChatGPT chat session with updated `context` details for the next pass. Repeat for as many passes as you need until the document(s) can be passed to another agent or ChatGPT thinking or Pro chat session for full implementation.

