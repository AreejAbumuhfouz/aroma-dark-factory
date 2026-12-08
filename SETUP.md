# SETUP.md — set up the factory in BAND Desktop

Source: docs.band.ai/band-desktop (Band Desktop 0.4.x, formerly "Jam").

## 1. Prerequisites
- A Band account (app.band.ai, free tier).
- At least one coding agent installed and signed in on this machine.
  For open-weight models use **OpenCode** (works with local Ollama models or open-weight models through an API).
  Claude Code, Codex, GitHub Copilot and ACP agents (Gemini CLI, Pi, Cursor) also work.
  Band Desktop does not provide model access: each runtime uses its own login or key.
- Docker, to test the built service with no network.

## 1b. Install OpenCode + a local open-weight model (macOS)
```
# OpenCode (coding agent runtime)
curl -fsSL https://opencode.ai/v2/install | bash

# Ollama (local models) — or download the app from ollama.com/download
brew install ollama
ollama serve            # keep running in its own terminal
ollama pull qwen3:8b    # a small open-weight model; pull a second family for the Verifier
```
OpenCode finds Ollama at http://127.0.0.1:11434 by itself. Open `opencode`, run `/models`, pick the model.
For API models instead: run `/connect` in OpenCode and choose OpenRouter (key in `OPENROUTER_API_KEY`, never in the repo).

## 2. Install Band Desktop
Download the installer for your platform from docs.band.ai/band-desktop/install:

| Platform | File |
|---|---|
| macOS Apple Silicon | jam-aarch64.dmg |
| macOS Intel | jam-x86_64.dmg |
| Windows x64 | jam-windows-x64-setup.exe |
| Linux Debian/Ubuntu | jam-amd64.deb |

Run the setup wizard: Start setup → Connect to Band (sign in in the browser) → leave on the coding agents you use
(turn on OpenCode) → you can skip the ready-made teams → turn on "Run Band in the background" → Open Band.

## 3. Readiness checks
- Settings > General → App, Daemon and Command-line tool all show versions, no warnings.
- Settings > Integrations → OpenCode (or Claude Code) switched on, not "Not working" / "Out of date".
- In a new terminal:
  ```
  band daemon status   # → daemon running (v0.4.x)
  band doctor          # every line starts with [ok]
  ```

## 4. Create the four seats
Agents → **New agent**, four times:

| Name | Handle | Instructions file | Runtime |
|---|---|---|---|
| Lead | lead | mandates/lead.md | OpenCode (small open-weight model) |
| Builder | builder | mandates/builder.md | OpenCode |
| Verifier | verifier | mandates/verifier.md | OpenCode, a different model family from Builder |
| Critic | critic | mandates/critic.md | OpenCode or another runtime |

- Identity step: Description ≥ 10 characters; Instructions → **Choose instructions file** → the mandate file.
- Runtime step: Working directory = the absolute path of this repo clone. Pick the model. Run **Runtime check** → Ready.
- Permission: "Allow automatically" so the factory runs without a human; keep it inside this repo folder.

## 5. Create the team and the room
Teams → **New team** → Name `AromaTeck Factory`, members: Lead, Builder, Verifier, Critic.
Team guidelines: paste the "Seats", "Stage pipeline" and "Gates" sections of FACTORY.md.
Open the team → **New room**.

## 6. Run
1. Start the screen recording (the room recording is required in the video).
2. Paste dispatch.md into the room. Agents address each other with @mentions.
3. Do not type in the room again until LEAD posts DONE.
4. Export the room into `logs/room/` and commit it.
