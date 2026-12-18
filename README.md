<p align="center">
  <img src="./assets/hero-banner.svg" alt="Tarik-ys — Ultra-lightweight desktop utilities and AI developer infrastructure" width="100%" />
</p>

<p align="center">
  <a href="https://tarik-ys.github.io/Tarik-ys/">Portfolio</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Tarik-ys/QuickCap">QuickCap v2.2.0</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Tarik-ys/swarm-forge">swarm-forge v0.3.0</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Tarik-ys?tab=repositories">Repositories</a>
</p>

---

### About

I build **ultra-lightweight desktop utilities** and **AI developer infrastructure** focused on low resource overhead, zero telemetry, and automated verification.

- **Snapshot:** `2 public repos` · `4 GitHub stars` · `197 passing tests` · `MIT`
- **Focus:** Native Windows capture pipelines, deterministic CLI tooling, multi-IDE agent governance, and static security auditing

---

### Featured Projects

<p align="center">
  <img src="./assets/projects-showcase.svg" alt="Featured Projects: QuickCap v2.2.0 and swarm-forge v0.3.0" width="100%" />
</p>

| Project | Summary | Stack | Metrics | Links |
| :--- | :--- | :--- | :--- | :--- |
| **[QuickCap](https://github.com/Tarik-ys/QuickCap)** (`v2.2.0`) | Lightweight Windows screen recorder with Instant Replay (`10s–5m`), live annotation, keystroke overlay, and MP3 extraction. | `C#` `.NET 8` `WinForms` `FFmpeg` `NAudio` | `~25 MB` RAM · `NVENC / AMF / QSV / x264` · `EN/TR/DE (267 keys)` · `101/101` CI · `MIT` | [Repo](https://github.com/Tarik-ys/QuickCap) · [Release](https://github.com/Tarik-ys/QuickCap/releases/tag/v2.2.0) · [Site](https://tarik-ys.github.io/QuickCap/) |
| **[swarm-forge](https://github.com/Tarik-ys/swarm-forge)** (`v0.3.0`) | Single source of truth for AI agent rules, skills, conflict detection, token budgets, security audits, and multi-agent swarm plans. | `TypeScript` `Node.js >= 20` `Zod` `Commander` `Vitest` `Biome` | `8 AI IDEs` · `12` CLI cmds · `17` rules · `10` skills · `4` presets · `96/96` tests · `MIT` | [Repo](https://github.com/Tarik-ys/swarm-forge) · [Release](https://github.com/Tarik-ys/swarm-forge/releases/tag/v0.3.0) |

**Supported AI IDEs (`swarm-forge`):** Antigravity, Cursor, Windsurf, GitHub Copilot, Claude Code, `AGENTS.md`, Gemini CLI, Cline.

---

### Engineering Principles

1. **Low Overhead** — Ship lean binaries and focused CLIs. QuickCap idles around `~25 MB` RAM with hardware encoder fallbacks (`NVENC`, `AMF`, `QSV`, `x264`), while `swarm-forge` tracks BPE-calibrated token budgets per target.
2. **Zero Telemetry** — No background tracking or hidden analytics. `swarm-forge` scans agent rules and skills across `17` security rules for prompt injections and secret leaks.
3. **Automated Verification** — Releases ship with green CI: `101/101` Windows CI tests in QuickCap and `96/96` Vitest tests in `swarm-forge` (`197/197` combined).

---

### Tech Stack

<p>
  <img src="https://img.shields.io/badge/C%23-.NET%208-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="C# .NET 8" />
  <img src="https://img.shields.io/badge/WinForms-Windows-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="WinForms" />
  <img src="https://img.shields.io/badge/FFmpeg-Media-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="FFmpeg" />
  <img src="https://img.shields.io/badge/NAudio-WASAPI-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="NAudio" />
  <img src="https://img.shields.io/badge/TypeScript-Strict-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-%3E%3D20-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="Node.js >= 20" />
  <img src="https://img.shields.io/badge/Zod-Schema-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="Zod" />
  <img src="https://img.shields.io/badge/Commander-CLI-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="Commander" />
  <img src="https://img.shields.io/badge/Vitest-96%2F96-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="Vitest" />
  <img src="https://img.shields.io/badge/Biome-Lint-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="Biome" />
  <img src="https://img.shields.io/badge/License-MIT-21262d?style=flat-square&labelColor=0d1117&color=21262d" alt="MIT License" />
</p>

---

<p align="center">
  <a href="https://tarik-ys.github.io/Tarik-ys/">tarik-ys.github.io/Tarik-ys</a>
</p>
