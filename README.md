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

The main build supports parallel sessions, conversation search, and manual resume. If a Terminal window closes, you can still read the saved chat. Choosing **Resume** reopens the same conversation in its original folder with its saved settings.

Two features are in development on separate branches.

- **Claude Agent SDK** — The SDK build moves session control into the local service. It can resume a saved chat after a restart and preserve an unsent draft while session controls update.
- **Agent swarms** — A browser view lets you follow a group of agents working on a shared task. The development build includes a handoff so you can review what each agent did.

[More projects](https://github.com/4areem)
