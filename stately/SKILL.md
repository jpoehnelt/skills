---
name: stately
description: Find, model, check, and visualize state machines with Stately and its bundled checker. Use when asked for a statechart, to find implicit state machines, to check protocol invariants or a fix, to review a change for state bugs, or to make an implicit machine explicit in XState.
---

# Stately

Repo facts come from `AGENTS.md` or `CLAUDE.md`. Read them for the flow's source and test entry points, the test commands, and the comparison base for a review.

Read the shared rules at the top of [Stately workflows](references/workflows.md), then follow the section that matches the request.

| Request | Workflow |
| --- | --- |
| Diagram a process, model an app flow, or document app behavior | [Generate a diagram](references/workflows.md#generate-a-diagram) or [model a flow](references/workflows.md#model-a-flow) |
| Show a machine, highlight a path, or replay a sequence | [Show a state machine](references/workflows.md#show-a-state-machine) or [present scenarios](references/workflows.md#present-scenarios) |
| Check a protocol, investigate an ordering bug, or check a TLA+ spec | [Check invariants](references/workflows.md#check-invariants) |
| Check whether a change fixes a broken rule | [Check a fix](references/workflows.md#check-a-fix) |
| Find state spread across flags, callbacks, or service boundaries | [Find implicit state machines](references/workflows.md#find-implicit-state-machines) |
| Replace implicit state with an explicit XState machine | [Make a machine explicit](references/workflows.md#make-a-machine-explicit) |
| Review a diff or pull request for state bugs | [Review a change for state bugs](references/workflows.md#review-a-change-for-state-bugs) |
| Import TLC evidence or reuse an existing verification workflow | [Pairing and imports](references/workflows.md#pairing-and-imports) |

Preserve the application's framework and test runner. Inspect, model, and check behavior without editing application code. Change the implementation when the user asks for an explicit machine or another code change.

Cite the source for modeled behavior. Report model verdicts and observed application test results separately. Replay actionable counterexamples through the application's public entry points when possible.

Run the bundled checker from the project directory. Open [native checking](references/native-checking.md) for rules and supported model inputs.

```sh
sh SKILL_DIR/scripts/upstream/stately-check check Flow.json --rules Flow.rules.json --out NEW_RUN_DIR --json
```

On Windows, pass the same arguments to `SKILL_DIR/scripts/upstream/stately-check.ps1` in PowerShell. Use [formal checking](references/formal-checking.md) for TLA+ inputs.

Discover the connected Stately tools before using hosted visualization or saving. Local checking works without a connection. If the host lacks a connection or sign-in, return the local results and an importable XState config. If a workflow needs clarification and the user is unavailable, continue with independent local work and report the specific unresolved step.
