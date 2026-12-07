<div align="center">
  <img src="https://avatars.githubusercontent.com/u/317308737?s=200&v=4" width="96" alt="Boxdawn" />
  <h1>Boxdawn</h1>
  <p><strong>A check between what an AI coding agent decides and what it runs.</strong></p>
  <p>
    <a href="https://github.com/boxdawn/guard">Boxdawn guard</a> ·
    <a href="https://github.com/boxdawn/guard#install">Install</a> ·
    <a href="https://github.com/boxdawn/guard/blob/main/PRIVACY.md">Privacy</a> ·
    <a href="https://github.com/boxdawn/guard/issues">Report a bug</a>
  </p>
</div>

---

AI coding agents run commands and change files on their own. Boxdawn guard sits in that gap, on your machine.

## Boxdawn guard

- **Checks commands before they run.** It denies or asks about the risky ones, with the reason, in Claude Code, GitHub Copilot CLI and Grok Build; in OpenAI Codex CLI, which cannot ask, it only denies.
- **Brings back deleted project files, in Claude Code.** Before each command it keeps a copy of the project, and `/boxdawn-guard:undo` puts one back.

```
claude plugin marketplace add boxdawn/guard
claude plugin install boxdawn-guard@boxdawn
```

Other agents, limits and what it does not see: [the guard's README](https://github.com/boxdawn/guard#supported-agents).

## Repositories

| | |
|---|---|
| [guard](https://github.com/boxdawn/guard) | Source, rules and tests. Source-available (FSL-1.1-ALv2). |
| [guard-copilot](https://github.com/boxdawn/guard-copilot) | Built files for GitHub Copilot CLI and OpenAI Codex CLI. |

Archived, kept for reference: [boxdawn](https://github.com/boxdawn/boxdawn) (the earlier trace analyzer) · [guard-plugin](https://github.com/boxdawn/guard-plugin) (the plugin directory edition) · [ci-notice-demo](https://github.com/boxdawn/ci-notice-demo) (a demo of the `ci_notice` setting).

## Contact

[contact@boxdawn.com](mailto:contact@boxdawn.com) · bugs and requests: [GitHub Issues](https://github.com/boxdawn/guard/issues) · using the guard? [Tell us in one line](https://github.com/boxdawn/guard/discussions/141)

Boxdawn is a startup in Seoul, South Korea, founded by [Sewon Jeon](https://x.com/imwon_dev).
