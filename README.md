<p align="center"><img src="icon.png" width="76" alt=""></p>
<h1 align="center">Trunkline</h1>
<p align="center"><strong>Manage parallel Claude Code sessions from a browser on your phone or laptop.</strong></p>
<p align="center">macOS · Swift · <a href="#roadmap">Roadmap</a> · <a href="https://kareemdev.co/blog/trunkline-live-session-messages">Engineering notes</a></p>

<p align="center"><img src="session-map.png" width="680" alt="Four sessions on a color-coded map alongside the Roofs Agency chat showing a sort order change and test results"></p>
<p align="center"><em>Mobile design preview with sample sessions and test results.</em></p>

## Follow a session from the map

The cache server is waiting for a decision. The API tests are done. Follow the blue line into Roofs Agency to see which files changed, check the diff, and read the test results while the other sessions keep running.

Trunkline runs on your Mac. Each session keeps its own conversation and tool history. You can search past chats and resume a disconnected session in its original folder with its saved settings.

## How a live reply becomes a saved message

Claude Code can spend several seconds writing a reply before the transcript contains the finished message. Trunkline displays the text as it arrives, then replaces the preview in place when the saved message appears.

```mermaid
flowchart LR
    A[Live output] --> B[Reply preview]
    C[Saved transcript] --> D[Completed reply]
    B -->|Replaced on save| D
```

## Roadmap

Two features are in development on separate branches.

- **Claude Agent SDK** — The SDK build moves session control into the local service. It can resume a saved chat after a restart and preserve an unsent draft while session controls update.
- **Agent swarms** — A browser view lets you follow a group of agents working on a shared task. The development build includes a handoff so you can review what each agent did.

[More projects](https://github.com/4areem)
