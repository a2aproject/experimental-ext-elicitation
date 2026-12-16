# A2A Protocol Extension: Elicitation (v1 Draft)

- **URI:** `https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1`
- **Type:** Profile Extension
- **Version:** 1.0.0 (draft)
- **A2A Target:** v1.0
- **Authors:** [Kuba Herczyński](https://github.com/herczyn) (Google)

## Abstract

During a task, an agent may need to ask the user for confirmation or structured input before
continuing — sometimes raising multiple independent requests in parallel (for example, approving
several tool calls in the same turn) or raising non-blocking questions while background work
continues.

This extension defines a task-scoped, stateful elicitation model over A2A v1.0. Agents advertise
JSON Schemas for elicitation payloads, client replies, and resolutions on their Agent Card; expose
durable elicitation state in `Task.metadata` and per-update deltas in
`TaskStatus.message.metadata`; and record canonical resolutions for both client-submitted replies
and server-side outcomes (such as timeouts, cancellations, or policy auto-resolutions).

For a simpler, per-request alternative covering a single blocking `input-required` prompt with an
inline JSON Schema and validation retry loop, see the
[Structured Input Extension](https://github.com/a2aproject/experimental-ext-structured-input).

## 1. Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT",
"RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in
[RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

JSON examples in this specification follow standard ProtoJSON camelCase encoding of the Protobuf
definitions in [Section 4](#4-data-model).

## 2. Extension URI

- **URI:** `https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1`
- **Constraint:** This is the only URI accepted for this version of the extension.

This URI is referred to as `EXT_URI` throughout the remainder of this document. It is an
identifier; HTTP resolution is not expected.

## 3. Activation and Extension Parameters

An agent that supports this extension MUST declare it in `AgentCard.capabilities.extensions`.
`AgentExtension.required` SHOULD be `false` when the agent provides plain-text fallbacks on
`TaskStatus.message` so extension-unaware clients can still inspect prompts, or `true` when
structured handling is strictly required.

Extension-aware clients SHOULD activate the extension by including `EXT_URI` in the
`A2A-Extensions` service parameter of their requests.

`AgentExtension.params` supports three optional JSON Schema fields:

| Parameter | Direction | Description |
| :--- | :--- | :--- |
| `elicitationSchema` | Server → Client | JSON Schema for `Elicitation.data` when the agent raises an elicitation. |
| `replySchema` | Client → Server | JSON Schema for the `DataPart` sent by the client in `SendMessage` / `SendStreamingMessage` when answering an elicitation. MAY be laxer than `resolutionSchema`, or omitted if the agent accepts free-form text replies. |
| `resolutionSchema` | Server → Client | JSON Schema for `Elicitation.resolution.data`. Describes the canonical resolution payload composed by the server (covering both client-triggered and server-side outcomes). |

`resolutionSchema` does not need to be a superset of `replySchema`. An agent MAY advertise a
simple or lax `replySchema` (or accept plain-text replies) and compose the canonical
`Elicitation.resolution.data` itself according to `resolutionSchema`.

Schemas SHOULD follow JSON Schema Draft 2020-12 unless an individual schema declares a different
dialect via `$schema`.

## 4. Data Model

```protobuf
syntax = "proto3";

package a2a.ext.elicitation.v1;

import "google/protobuf/struct.proto";

// Stored in Task.metadata[EXT_URI] (full snapshot of all elicitations on the task)
// and TaskStatus.message.metadata[EXT_URI] (delta for that status update).
message ElicitationTaskMetadata {
  repeated Elicitation elicitations = 1;
}

// Stored in Message.metadata[EXT_URI] on client SendMessage / SendStreamingMessage calls.
message ElicitationMessageMetadata {
  repeated string elicitation_ids = 1;
}

enum ElicitationState {
  ELICITATION_STATE_UNSPECIFIED = 0;
  // Open and awaiting a reply, but does not block task execution (task stays WORKING).
  ELICITATION_STATE_WAITING = 1;
  // Open and blocks task progress until resolved (task enters INPUT_REQUIRED).
  ELICITATION_STATE_BLOCKED = 2;
  // Terminal state (closed by a client reply or by the server). Details are in resolution.
  ELICITATION_STATE_RESOLVED = 3;
}

message ElicitationResolution {
  // ID of the client Message in the task history that triggered the resolution.
  // Set for client-closed elicitations; omitted when resolved by the server
  // (e.g., timeout, cancellation, or policy auto-resolution).
  optional string message_id = 1;

  // Canonical resolution JSON value composed by the server (conforming to resolutionSchema).
  // Does not need to equal the raw client reply referenced by message_id.
  google.protobuf.Value data = 2;
}

message Elicitation {
  // Unique identifier for this elicitation within the task.
  string elicitation_id = 1;
  ElicitationState state = 2;
  // JSON value describing what is being elicited (conforms to elicitationSchema).
  google.protobuf.Value data = 3;
  // Populated when state is ELICITATION_STATE_RESOLVED.
  ElicitationResolution resolution = 4;
  google.protobuf.Struct metadata = 5;
}
```

Each `elicitation_id` MUST be unique within its task and MUST NOT be reused for a different
elicitation.

Because `Elicitation.data` and `ElicitationResolution.data` use `google.protobuf.Value`, schemas
are not restricted to JSON objects and MAY represent any valid JSON value (object, array, string,
number, boolean, or null).

## 5. Wire Placement

Because `TaskStatus` in core A2A only contains `state`, `message`, and `timestamp` (no top-level
`metadata` field), status updates carry elicitation deltas on `TaskStatus.message.metadata`:

- **`Task.metadata[EXT_URI].elicitations`**: Holds the full set of elicitations for the task (both
  open `WAITING` / `BLOCKED` items and `RESOLVED` items), so `GetTask` callers receive the
  complete state in one place.
- **`TaskStatus.message.metadata[EXT_URI].elicitations`**: Holds only the elicitations created or
  updated in that status event. `TaskStatus.message.extensions` MUST include `EXT_URI`, and
  `TaskStatus.message.parts` SHOULD carry a human-readable plain-text fallback for clients that do
  not implement the extension.
- **`Message.metadata[EXT_URI].elicitationIds`**: Sent by extension-aware clients on
  `SendMessage` / `SendStreamingMessage` to specify which elicitation(s) the message answers.
  `Message.extensions` MUST include `EXT_URI` on reply messages that carry this metadata. Regular
  client messages that do not answer an elicitation SHOULD NOT include this metadata or list
  `EXT_URI` in `Message.extensions`.

## 6. Lifecycle and Resolution

- **Raising elicitations:** When an agent emits one or more blocking elicitations
  (`ELICITATION_STATE_BLOCKED`), the task MUST transition to `TASK_STATE_INPUT_REQUIRED`. If the
  agent only emits non-blocking elicitations (`ELICITATION_STATE_WAITING`), the task remains in
  `TASK_STATE_WORKING`. Multiple elicitations MAY be emitted in parallel, each with its own
  `elicitationId` and `data` payload, while `TaskStatus.message.parts` provides a plain-text
  fallback.
- **Resuming the task:** The task MUST stay in `TASK_STATE_INPUT_REQUIRED` as long as at least one
  elicitation is in `ELICITATION_STATE_BLOCKED`. Once all blocked elicitations transition to
  `ELICITATION_STATE_RESOLVED`, the task returns to `TASK_STATE_WORKING`.
- **Client-closed elicitations:** When a client sends a reply referencing `elicitationIds`, the
  server MAY transition the targeted elicitation(s) to `ELICITATION_STATE_RESOLVED`, set
  `resolution.messageId` to the client's `Message.messageId`, and populate `resolution.data` with
  the canonical resolution payload conforming to `resolutionSchema`.
- **Server-closed elicitations:** If an elicitation times out, is canceled when the task
  terminates, or is auto-resolved by a server-side policy/rule without waiting for user input, the
  server transitions it to `ELICITATION_STATE_RESOLVED`, MUST omit `resolution.messageId`, and
  populates `resolution.data` with the server-side outcome conforming to `resolutionSchema`.

## 7. Server Validation

How strictly client replies are validated is left to the server implementation:

- **Conversational agents** MAY treat `elicitationIds` as optional and allow free-form user
  messages even while an elicitation is `ELICITATION_STATE_BLOCKED`, using the model to interpret
  the reply and compose `resolution.data`.
- **Structured / strict agents** (such as tool confirmation gates) MAY reject requests with
  `INVALID_ARGUMENT` or `FAILED_PRECONDITION` if `elicitationIds` is missing while blocked, if the
  payload does not match `replySchema`, if an unknown `elicitationId` is referenced, if a
  conflicting reply is sent for an already-resolved elicitation, or if multiple `elicitationIds`
  are passed in one message when the server requires a single reply per message.

## 8. End-to-End Example

The following example illustrates an operations agent that asks for confirmation before executing
a destructive action.

### 8.1 Agent Card

```json
{
  "name": "Infrastructure Operations Agent",
  "supportedInterfaces": [
    {
      "url": "https://agent.example.com/a2a",
      "protocolBinding": "HTTP+JSON",
      "protocolVersion": "1.0"
    }
  ],
  "version": "1.0.0",
  "capabilities": {
    "streaming": true,
    "extensions": [
      {
        "uri": "https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1",
        "description": "Task-scoped human-in-the-loop confirmations and elicitations.",
        "required": false,
        "params": {
          "elicitationSchema": {
            "type": "object",
            "required": ["prompt", "action"],
            "properties": {
              "prompt": { "type": "string" },
              "action": {
                "type": "object",
                "required": ["tool", "target"],
                "properties": {
                  "tool": { "type": "string" },
                  "target": { "type": "string" }
                }
              },
              "expiresAt": { "type": "string", "format": "date-time" }
            }
          },
          "replySchema": {
            "type": "object",
            "required": ["decision"],
            "properties": {
              "decision": { "type": "string", "enum": ["approve", "deny"] }
            }
          },
          "resolutionSchema": {
            "type": "object",
            "required": ["outcome"],
            "properties": {
              "outcome": {
                "type": "string",
                "enum": ["approved", "denied", "timed_out", "auto_approved"]
              },
              "policyRuleId": { "type": "string" }
            }
          }
        }
      }
    ]
  }
}
```

### 8.2 Starting the Turn and Emitting an Elicitation

The client starts a task with `SendStreamingMessage`:

```json
{
  "message": {
    "messageId": "msg-user-1",
    "role": "ROLE_USER",
    "parts": [
      {
        "text": "Delete the idle staging VM instance-1 in us-central1-a."
      }
    ]
  }
}
```

The agent creates task `t1`, starts working, and raises blocking elicitation `e1` in a
`TaskStatusUpdateEvent`:

```json
{
  "statusUpdate": {
    "taskId": "t1",
    "contextId": "ctx-1",
    "status": {
      "state": "TASK_STATE_INPUT_REQUIRED",
      "timestamp": "2026-12-16T12:00:02Z",
      "message": {
        "messageId": "msg-status-elicitation-e1",
        "role": "ROLE_AGENT",
        "parts": [
          {
            "text": "Approve action: delete_vm on us-central1-a/instance-1?"
          }
        ],
        "extensions": [
          "https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1"
        ],
        "metadata": {
          "https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1": {
            "elicitations": [
              {
                "elicitationId": "e1",
                "state": "ELICITATION_STATE_BLOCKED",
                "data": {
                  "prompt": "Approve action: delete_vm on us-central1-a/instance-1?",
                  "action": {
                    "tool": "delete_vm",
                    "target": "us-central1-a/instance-1"
                  },
                  "expiresAt": "2026-12-16T12:15:02Z"
                }
              }
            ]
          }
        }
      }
    }
  }
}
```

### 8.3 Polling the Task

A client calling `GetTask` while `e1` is pending receives the full snapshot in `Task.metadata`:

```json
{
  "id": "t1",
  "contextId": "ctx-1",
  "status": {
    "state": "TASK_STATE_INPUT_REQUIRED",
    "timestamp": "2026-12-16T12:00:02Z",
    "message": {
      "messageId": "msg-status-elicitation-e1",
      "role": "ROLE_AGENT",
      "parts": [
        {
          "text": "Approve action: delete_vm on us-central1-a/instance-1?"
        }
      ]
    }
  },
  "metadata": {
    "https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1": {
      "elicitations": [
        {
          "elicitationId": "e1",
          "state": "ELICITATION_STATE_BLOCKED",
          "data": {
            "prompt": "Approve action: delete_vm on us-central1-a/instance-1?",
            "action": {
              "tool": "delete_vm",
              "target": "us-central1-a/instance-1"
            },
            "expiresAt": "2026-12-16T12:15:02Z"
          }
        }
      ]
    }
  }
}
```

### 8.4 Resolving via Client Reply

The user approves the action, and the client sends `SendStreamingMessage` referencing
`elicitationIds: ["e1"]` with a `DataPart` conforming to `replySchema`:

```json
{
  "message": {
    "messageId": "msg-user-decision-e1",
    "taskId": "t1",
    "contextId": "ctx-1",
    "role": "ROLE_USER",
    "parts": [
      {
        "data": {
          "decision": "approve"
        },
        "mediaType": "application/json"
      }
    ],
    "extensions": [
      "https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1"
    ],
    "metadata": {
      "https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1": {
        "elicitationIds": ["e1"]
      }
    }
  }
}
```

The agent marks `e1` as `ELICITATION_STATE_RESOLVED`, links `resolution.messageId` to
`"msg-user-decision-e1"`, composes `resolution.data` conforming to `resolutionSchema`, and
resumes the task in `TASK_STATE_WORKING`:

```json
{
  "statusUpdate": {
    "taskId": "t1",
    "contextId": "ctx-1",
    "status": {
      "state": "TASK_STATE_WORKING",
      "timestamp": "2026-12-16T12:00:15Z",
      "message": {
        "messageId": "msg-status-resolved-e1",
        "role": "ROLE_AGENT",
        "parts": [
          {
            "text": "Approval received for elicitation e1. Resuming execution."
          }
        ],
        "extensions": [
          "https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1"
        ],
        "metadata": {
          "https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1": {
            "elicitations": [
              {
                "elicitationId": "e1",
                "state": "ELICITATION_STATE_RESOLVED",
                "data": {
                  "prompt": "Approve action: delete_vm on us-central1-a/instance-1?",
                  "action": {
                    "tool": "delete_vm",
                    "target": "us-central1-a/instance-1"
                  },
                  "expiresAt": "2026-12-16T12:15:02Z"
                },
                "resolution": {
                  "messageId": "msg-user-decision-e1",
                  "data": {
                    "outcome": "approved"
                  }
                }
              }
            ]
          }
        }
      }
    }
  }
}
```

### 8.5 Parallel Elicitations

If an agent emits two blocking elicitations (`e1` and `e2`) in the same turn and the client
resolves `e1` first, `e1` transitions to `ELICITATION_STATE_RESOLVED` while `e2` stays
`ELICITATION_STATE_BLOCKED`. The task remains in `TASK_STATE_INPUT_REQUIRED` until `e2` is also
resolved:

```json
{
  "statusUpdate": {
    "taskId": "t1",
    "contextId": "ctx-1",
    "status": {
      "state": "TASK_STATE_INPUT_REQUIRED",
      "timestamp": "2026-12-16T12:01:00Z",
      "message": {
        "messageId": "msg-status-resolved-e1-still-blocked",
        "role": "ROLE_AGENT",
        "parts": [
          {
            "text": "Approval received for e1. Still waiting on e2."
          }
        ],
        "extensions": [
          "https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1"
        ],
        "metadata": {
          "https://github.com/a2aproject/experimental-ext-elicitation/tree/main/v1": {
            "elicitations": [
              {
                "elicitationId": "e1",
                "state": "ELICITATION_STATE_RESOLVED",
                "resolution": {
                  "messageId": "msg-user-decision-e1",
                  "data": {
                    "outcome": "approved"
                  }
                }
              }
            ]
          }
        }
      }
    }
  }
}
```

### 8.6 Server-Side Timeout and Policy Auto-Resolution

When an elicitation is closed by the server without a client reply, the server transitions it to
`ELICITATION_STATE_RESOLVED`, omits `resolution.messageId`, and populates `resolution.data`:

Timeout example:

```json
{
  "elicitationId": "e1",
  "state": "ELICITATION_STATE_RESOLVED",
  "data": {
    "prompt": "Approve action: delete_vm on us-central1-a/instance-1?",
    "action": {
      "tool": "delete_vm",
      "target": "us-central1-a/instance-1"
    }
  },
  "resolution": {
    "data": {
      "outcome": "timed_out"
    }
  }
}
```

Policy auto-resolution example:

```json
{
  "elicitationId": "e3",
  "state": "ELICITATION_STATE_RESOLVED",
  "data": {
    "prompt": "Approve action: stop_vm on us-central1-a/instance-2?",
    "action": {
      "tool": "stop_vm",
      "target": "us-central1-a/instance-2"
    }
  },
  "resolution": {
    "data": {
      "outcome": "auto_approved",
      "policyRuleId": "allow-staging-stop-vm"
    }
  }
}
```
