# Agent Context Lifecycle Protocol

ACLP lets an agent harness report lifecycle events (input, model calls, tool calls, runs, sessions) to a server and wait for the server's answer at the points where the harness can pause. Messages are JSON-RPC 2.0 with a fixed schema per event, sent over HTTP by default or over stdio.

## Example

In this HTTP exchange, the integration defines `context` as a list of strings. The harness asks for context before sending user input to the model (selected headers shown):

```http
POST /aclp HTTP/1.1
Content-Type: application/json
Authorization: Bearer <token>

{"jsonrpc": "2.0", "id": "input-1", "method": "input.submitted",
 "params": {"sessionId": "session-1", "content": [{"type": "text", "text": "Create a TypeScript class."}]}}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"jsonrpc": "2.0", "id": "input-1", "result": {"context": ["Prefer plain functions over classes."]}}
```

The harness validates the result against the schema it installed for this callback, then applies it. Without an `id`, the invocation is a notification. The harness continues without waiting for the callback. An empty HTTP `202 Accepted` confirms admission only.

## Specification

- [Protocol](docs/protocol.md): messages, validation, requests, notifications, identity and consent, and the HTTP and stdio bindings.
- [Events](docs/events.md): the 43 standard events and their parameters.
- [Schema](docs/schema.json): the Draft-07 JSON Schema for every message.

## SDKs

TypeScript, Rust and Python SDKs live in [superaligned-to/aclp-sdk](https://github.com/superaligned-to/aclp-sdk).

Licensed under [MIT](LICENSE).
