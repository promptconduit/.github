<div align="center">
  <h1>• Prompt Conduit</h1>
  <p><strong>Capture, analyze, and evolve your AI coding sessions into reusable skills.</strong></p>
  <p>Works with Claude Code, Cursor, and Gemini CLI.</p>

  <a href="https://promptconduit.dev">Website</a> •
  <a href="https://promptconduit.dev/docs">Docs</a> •
  <a href="https://github.com/promptconduit/cli/issues">Issues</a>
</div>

---

## What We Build

**PromptConduit** is an open-core developer tool that captures every prompt, tool call, and session event from your AI coding assistant — then turns that data into insights and reusable skills.

```bash
# No account needed — generate skills from your existing transcripts
brew install promptconduit/tap/promptconduit
promptconduit skills generate --local
```

---

## Repositories

| Repo | Description | Language |
|------|-------------|----------|
| [cli](https://github.com/promptconduit/cli) | CLI that captures events from AI coding tools and forwards to the platform | Go |
| [app](https://github.com/promptconduit/app) | Native macOS menu bar app for session tracking and skills management | Swift |
| [homebrew-tap](https://github.com/promptconduit/homebrew-tap) | Homebrew formulae for distributing the CLI | Ruby |

---

## How It Works

```
AI Tools (Claude Code, Cursor, Gemini CLI)
        │
        ▼  hooks
  promptconduit hook          ← raw event captured
        │
        ▼  async, non-blocking
  /v1/events/raw              ← platform API
        │
        ▼  server-side adapters
  Sessions · Insights · Skills
```

The CLI is a thin client — it wraps raw events in an envelope and forwards them. All normalization and analysis happens server-side.

---

## Contributing

All client repos are MIT licensed and open to contributions. The most valuable contribution is adding support for a new AI tool.

If you're working in the CLI repo with Claude Code, run `/add-tool <name>` for a step-by-step guide.

See [CONTRIBUTING.md](https://github.com/promptconduit/cli/blob/main/.github/CONTRIBUTING.md) in the CLI repo to get started.
