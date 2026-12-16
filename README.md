# Elicitation Extension

> **Experimental:** This extension currently has experimental status — breaking changes are possible and community feedback is much appreciated. To learn more about the extension lifecycle, please refer to [A2A Extension and Protocol Binding Governance](https://a2a-protocol.org/latest/topics/extension-and-binding-governance/).

This repository contains the specification for the **Elicitation Extension** for the Agent2Agent (A2A) protocol.

## Purpose

During a task, an agent may need to ask the user for confirmation or structured input before continuing — sometimes raising multiple independent requests in parallel (for example, approving several tool calls in the same turn) or raising non-blocking questions while background work continues.

The Elicitation extension standardizes task-scoped, stateful human-in-the-loop requests over A2A:

- **Parallel & non-blocking elicitations:** Raise multiple independent elicitations in the same task, marked as blocking (`ELICITATION_STATE_BLOCKED`) or non-blocking (`ELICITATION_STATE_WAITING`), while leaving the agent in control of the overall task state (`TASK_STATE_WORKING` vs `TASK_STATE_INPUT_REQUIRED`).
- **Durable task state:** Expose the full set of open and resolved elicitations on `Task.metadata` for `GetTask` callers, with per-event deltas on `TaskStatus.message.metadata`.
- **Agent Card schemas:** Advertise JSON Schemas for elicitation payloads, client replies, and canonical server-composed resolutions in `AgentExtension.params`.
- **Client- and server-side resolution:** Record canonical outcomes for both user replies (linked via `resolution.messageId`) and server-side closures such as timeouts, cancellations, or policy auto-resolutions.

This extension follows up on [a2aproject/A2A#2149](https://github.com/a2aproject/A2A/pull/2149), where TSC feedback favored prototyping elicitations as an A2A Extension before considering core protocol changes.

## Related Extensions

If you only need a simpler, per-request version of this idea — a single blocking `input-required` prompt with an inline JSON Schema and a validation retry loop, without parallel or non-blocking items, durable task-level state, or server-composed resolutions — see the [Structured Input Extension](https://github.com/a2aproject/experimental-ext-structured-input).

## Specification

The full v1 specification can be found [here](./v1/spec.md).
