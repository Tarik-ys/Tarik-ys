<img src="./assets/hero-banner.svg" alt="Tarik-ys" width="100%" />

[![Projects](https://img.shields.io/badge/Projects-3-161b22?style=flat-square&labelColor=0d1117)](https://github.com/Tarik-ys?tab=repositories)
[![Tests](https://img.shields.io/badge/Tests-513%20passing-161b22?style=flat-square&labelColor=0d1117)](https://tarik-ys.github.io/Tarik-ys/#standards)
[![License: MIT](https://img.shields.io/badge/License-MIT-161b22?style=flat-square&labelColor=0d1117)](https://github.com/Tarik-ys?tab=repositories)
[![Portfolio](https://img.shields.io/badge/Portfolio-tarik--ys.github.io-161b22?style=flat-square&labelColor=0d1117)](https://tarik-ys.github.io/Tarik-ys/)

Software developer focused on lightweight Windows utilities and AI developer tooling. Everything here is open source under MIT, ships with automated tests, and avoids telemetry.

- **Portfolio:** [tarik-ys.github.io/Tarik-ys](https://tarik-ys.github.io/Tarik-ys/)
- **Repositories:** [github.com/Tarik-ys](https://github.com/Tarik-ys?tab=repositories)

### Projects

<img src="./assets/projects-showcase.svg" alt="QuickCap v2.3.0, swarm-forge v0.6.0, and mcp-diet v0.2.0" width="100%" />

- **[QuickCap](https://github.com/Tarik-ys/QuickCap)** — Low-overhead Windows screen recorder (`C#`, `.NET 8`, `FFmpeg`, `NAudio`) with Recording Profiles (4 built-in + custom JSON), Timed Auto-Stop, WebM VP9/Opus export, Instant Replay, live annotation, keystroke overlay, MP3 extraction, and `EN/TR/DE` localization (`175` Windows CI tests). [Release v2.3.0](https://github.com/Tarik-ys/QuickCap/releases/tag/v2.3.0) · [Website](https://tarik-ys.github.io/QuickCap/)
- **[swarm-forge](https://github.com/Tarik-ys/swarm-forge)** — CLI and library (`TypeScript`, `Node.js`, `Zod`) to manage agent rules, reusable skills, per-file context inspection (`explain`), cross-IDE `migrate` parity matrix, dependency `graph` (Mermaid/DOT/JSON), security audits, 18 CLI commands, and 8 MCP governance tools across 8 AI IDEs (`237` Linux CI tests). [Release v0.6.0](https://github.com/Tarik-ys/swarm-forge/releases/tag/v0.6.0) · [Website](https://tarik-ys.github.io/swarm-forge/)
- **[mcp-diet](https://github.com/Tarik-ys/mcp-diet)** — Zero-runtime-dependency CLI and library (`TypeScript`, `Node.js`, `MCP`) with 10 CLI commands to audit, slim, PR-`diff` regression gate, detect multi-server `overlap`, and `bench` Model Context Protocol token bloat across AI coding IDEs (`101` Vitest tests). [Release v0.2.0](https://github.com/Tarik-ys/mcp-diet/releases/tag/v0.2.0) · [Website](https://tarik-ys.github.io/mcp-diet/)

### Verified Live Benchmarks

Real measurements from the built release artifacts (`mcp-diet v0.2.0 --live` inspecting live `swarm-forge v0.6.0 mcp`, plus `QuickCap v2.3.0` FFmpeg `tr-TR` clip encode):

| Benchmark | Measured Result | Detail |
| --- | --- | --- |
| `mcp-diet audit --live` → `swarm-forge mcp` | **`1,000` tok/turn · Grade `A+`** | `8` tools (`277` desc / `629` schema tok), `0.5%` of 200k ctx, `$15.00/mo` uncached / `$1.77/mo` cached, `1` info finding (`CLI_CANDIDATE`), `248 ms` wall |
| `mcp-diet slim --live` → `swarm-forge mcp` | **`1,000 → 1,000` tok (`0` bloat)** | Already compact schema (`218 ms` wall); CLI stub est. `80–120` tok/turn (`-88%` to `-92%`) |
| `mcp-diet diff` (sample v1 → v2) | **`2,400 → 896` tok (`-62.7%`)** | Grade `C → A`, `-$22.56/mo` uncached / `-$2.66/mo` cached |
| `QuickCap` FFmpeg `WebM` (VP9 + Opus) | **`822,030` B · `5,737 ms`** | 5.00 s `1920x1080` clip (`1,100,292` B input) under `tr-TR` |
| `QuickCap` FFmpeg `MP3` (`192k`) | **`120,416` B · `137 ms`** | 5.00 s `1920x1080` clip audio extract under `tr-TR` |

### Stack

`C# / .NET 8` · `WinForms` · `FFmpeg` · `NAudio` · `TypeScript` · `Node.js` · `MCP` · `Zod` · `Vitest` · `GitHub Actions`
