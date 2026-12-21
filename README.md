# Trunkline

A browser view of Claude Code sessions running on a Mac. I wanted to check which session needed my attention without switching between terminal windows.

**Status** · In development for macOS. This is a product walkthrough. The implementation is private.

## One session, two views

Imagine a coding agent running a test suite while another edits a file. The session list shows what each is doing. Open one to follow its conversation, inspect tool calls and see the latest output.

| What happens on the Mac | What the browser shows |
| --- | --- |
| A session starts a tool call | The current action and elapsed time |
| A long reply begins | Text as it arrives |
| The reply is saved | One completed message in the same position |
| Tool calls accumulate | Recent steps stay visible and earlier steps collapse |

## Why the live view needs two inputs

The transcript gives a durable record of the conversation. During a long response, waiting for the completed message makes a busy agent look idle. Showing only the stream creates a different problem when the saved message arrives.

The design uses a temporary preview and replaces it with the saved message. Both represent the same reply.

```mermaid
flowchart LR
    A[Live output] --> B[Reply preview]
    C[Saved transcript] --> D[Completed reply]
    B -->|Replaced on save| D
```

## My role

I defined the product behavior and directed AI coding agents that implemented the Swift service and browser interface. The scenarios above illustrate the workflow without exposing real session content.

[More projects](https://github.com/4areem)
