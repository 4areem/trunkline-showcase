# Trunkline

**Manage parallel Claude Code sessions from one browser workspace.** Start a session, follow live tool calls and see which task needs your input without cycling through terminal windows.

Trunkline runs on macOS. This public walkthrough covers the workflow and design. The source code stays private.

## A workflow across three sessions

Suppose you’re changing an API. One Claude Code session works on the endpoint, a second runs tests and a third checks which callers need updating. You want to know where to step in.

In Trunkline, you can scan all three sessions, open the failing test run and inspect its output while the other two continue. Each session keeps its own conversation and tool history. You decide how to divide the work and when to pass context between sessions.

## Inside a session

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

## Roadmap

- **Claude Agent SDK migration** · Move session management into the local service so each session can run without a dedicated Terminal window. The goal is a lighter setup with fewer processes to manage.
- **Agent swarms** · Let a group of agents divide a shared task, exchange findings and bring their work back together for review. Today the developer coordinates the sessions.

[More projects](https://github.com/4areem)
