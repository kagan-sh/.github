<p align="center">
  <img src="https://raw.githubusercontent.com/kagan-sh/kagan/main/assets/brand/kagan-app-icon.svg" width="88" alt="kagan" />
</p>

<h3 align="center">kagan.sh</h3>

<p align="center">Native, local-first developer tools for coding with AI agents. No account. No telemetry.</p>

<p align="center">
  <a href="https://kagan.sh">kagan.sh</a> ·
  <a href="https://docs.kagan.sh">Docs</a> ·
  <a href="https://vocodr.app">Vocodr</a> ·
  <a href="https://www.youtube.com/@kagan_sh">YouTube</a> ·
  <a href="https://github.com/kagan-sh/kagan/discussions">Discussions</a>
</p>

---

### Projects

| Project | What it is | Platforms | License |
|---|---|---|---|
| **[kagan](https://github.com/kagan-sh/kagan)** | Native Rust + GPUI agentic IDE you extend by asking — run 14 coding agents in isolated git worktrees with diff review and human-approved plugins | macOS, Windows, Linux | Apache 2.0 |
| **[plugins](https://github.com/kagan-sh/plugins)** | Official plugins for Kagan (`kanban`, `canvas`, `vscodium`, `acp-registry`, `auto-name`) | Cross-platform | MIT |
| **[vocodr](https://github.com/kagan-sh/vocodr)** | 100% local two-way voice, Call Mode, and **Talk and Draw** for Claude Code, Codex, Cursor, Kagan, and any terminal agent | macOS 26+ (Apple Silicon) | Apache 2.0 |
| **[gpui-fast](https://github.com/kagan-sh/gpui-fast)** | Fork of `longbridge/gpui-fast` powering Kagan's retained-mode GPU rendering and offscreen capture | macOS, Windows, Linux | Apache 2.0 |

### Install via Homebrew (macOS)

```bash
brew tap kagan-sh/tap
brew trust --tap kagan-sh/tap
brew install --cask kagan-sh/tap/kagan    # Kagan IDE
brew install --cask kagan-sh/tap/vocodr   # Vocodr voice app
```

Or download signed installers for macOS, Windows, and Linux from [kagan releases](https://github.com/kagan-sh/kagan/releases) and [vocodr releases](https://github.com/kagan-sh/vocodr/releases).
