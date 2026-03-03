# MIA - AI Code Assistant

AI coding assistant for VS Code. MIA reads, writes, searches, and refactors your codebase autonomously — powered by Claude, GPT, and DeepSeek.

## Features

- **Agentic coding** — MIA autonomously reads, edits, searches, and navigates your codebase to complete tasks end-to-end
- **Multi-model** — Claude Sonnet, Claude Haiku, GPT-5.2, GPT-4.1-mini, DeepSeek Chat, DeepSeek Reasoner
- **Terminal access** — Run tests, builds, installs, git commands, linters directly from chat
- **Image generation** — Generate images from text prompts, displayed directly in chat
- **Smart context** — BM25 + embedding search with import graph analysis to find the right files automatically
- **Diff review** — Preview all changes before applying them. One-click revert if needed
- **Self-correction** — MIA detects when its changes break something and automatically tries a different approach
- **Right-click menu** — Ask, Refactor, Explain, Fix, Generate Tests on any selection

## Install

Download the latest `.vsix` from [Releases](https://github.com/SymbiozTechnologie/MIA-Code-Assistant/releases), then:

in VS Code: **Extensions** > `...` > **Install from VSIX...**

Or

```
code --install-extension mia-assistant-1.0.8.vsix
```

## Getting Started

1. Install the extension
2. Sign in with your [Symbioz](https://symbioz-ai.com) account (`MIA: Login with Symbioz`)
3. Open the chat with `Ctrl+Shift+M` (or `Cmd+Shift+M` on Mac)
4. Ask MIA to help with your code

## Keyboard Shortcuts

| Shortcut       | Action              |
| -------------- | ------------------- |
| `Ctrl+Shift+M` | Open MIA Chat       |
| `Ctrl+Shift+A` | Ask about selection |

## Commands

Open the Command Palette (`Ctrl+Shift+P`) and type `MIA:` to see all commands:

| Command                    | Description                |
| -------------------------- | -------------------------- |
| `MIA: Open Chat`           | Open the MIA chat panel    |
| `MIA: Ask about selection` | Ask about highlighted code |
| `MIA: Refactor selection`  | Refactor highlighted code  |
| `MIA: Explain this code`   | Explain highlighted code   |
| `MIA: Fix this error`      | Analyze and fix errors     |
| `MIA: Generate tests`      | Generate unit tests        |
| `MIA: Login with Symbioz`  | Sign in to your account    |
| `MIA: Show Account`        | View account and credits   |

## Requirements

- VS Code 1.85+
- A [Symbioz](https://symbioz-ai.com) account

## License

[MIT](LICENSE)
