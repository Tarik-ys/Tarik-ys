<img src="./assets/hero-banner.svg" alt="Tarik-ys" width="100%" />

[![Projects](https://img.shields.io/badge/Projects-3-161b22?style=flat-square&labelColor=0d1117)](https://github.com/Tarik-ys?tab=repositories)
[![Tests](https://img.shields.io/badge/Tests-500%20passing-161b22?style=flat-square&labelColor=0d1117)](https://tarik-ys.github.io/Tarik-ys/#standards)
[![Stack](https://img.shields.io/badge/Stack-C%23%20%26%20Python-161b22?style=flat-square&labelColor=0d1117)](#stack)
[![License: MIT](https://img.shields.io/badge/License-MIT-161b22?style=flat-square&labelColor=0d1117)](https://github.com/Tarik-ys?tab=repositories)
[![Portfolio](https://img.shields.io/badge/Portfolio-tarik--ys.github.io-161b22?style=flat-square&labelColor=0d1117)](https://tarik-ys.github.io/Tarik-ys/)

Software developer building **C# / .NET 8** Windows utilities and **Python 3.11+** AI developer tooling. Everything here is open source under MIT, ships with automated tests, and avoids telemetry.

- **Portfolio:** [tarik-ys.github.io/Tarik-ys](https://tarik-ys.github.io/Tarik-ys/)
- **Repositories:** [github.com/Tarik-ys](https://github.com/Tarik-ys?tab=repositories)

### Projects

<img src="./assets/projects-showcase.svg" alt="QuickCap v2.4.0, swarm-forge v1.0.0, and mcp-diet v1.0.0" width="100%" />

- **[QuickCap](https://github.com/Tarik-ys/QuickCap)** — Low-overhead Windows screen recorder (`C#`, `.NET 8`, `FFmpeg`, `NAudio`) optimized with `FrozenDictionary`, `[GeneratedRegex]`, `SearchValues<char>`, and lazy tray icons (`39.14 MB` working set). Ships with Recording Profiles, Timed Auto-Stop, WebM VP9/Opus export, Instant Replay, live annotation, MP3 extraction, and `EN/TR/DE` localization (`180` xUnit tests). [Release v2.4.0](https://github.com/Tarik-ys/QuickCap/releases/tag/v2.4.0) · [Website](https://tarik-ys.github.io/QuickCap/)
- **[swarm-forge](https://github.com/Tarik-ys/swarm-forge)** — CLI and library (`Python 3.11+`, `PyYAML`) to manage agent rules, reusable skills, per-file context inspection (`explain`), cross-IDE `migrate` parity matrix, dependency `graph` (Mermaid/DOT/JSON), security audits, 18 CLI commands, and 8 MCP governance tools across 8 AI IDEs (`208` pytest tests in `1.96 s`). Run via `pip install swarm-forge` or `uvx swarm-forge`. [Release v1.0.0](https://github.com/Tarik-ys/swarm-forge/releases/tag/v1.0.0) · [Website](https://tarik-ys.github.io/swarm-forge/)
- **[mcp-diet](https://github.com/Tarik-ys/mcp-diet)** — Zero-runtime-dependency pure Python stdlib CLI and library (`Python 3.11+`, `0` runtime deps, `MCP`) with 10 CLI commands to audit, slim, PR-`diff` regression gate, detect multi-server `overlap`, and `bench` Model Context Protocol token bloat across AI coding IDEs (`112` pytest tests). Run via `pip install mcp-diet` or `uvx mcp-diet`. [Release v1.0.0](https://github.com/Tarik-ys/mcp-diet/releases/tag/v1.0.0) · [Website](https://tarik-ys.github.io/mcp-diet/)

### Verified Live Benchmarks

Real measurements from the released artifacts (live Python↔Python `mcp-diet v1.0.0 --live` inspecting `swarm-forge v1.0.0 mcp`, plus `QuickCap v2.4.0` Release xUnit micro-benchmarks):

| Benchmark | Measured Result | Detail |
| --- | --- | --- |
| `mcp-diet audit --live` → `swarm-forge mcp` | **`1,000` tok/turn · Grade `A+`** | `8` tools (`277` desc / `629` schema tok), `0.5%` of 200k ctx, `$15.00/mo` uncached / `$1.77/mo` cached, `1` info finding (`CLI_CANDIDATE`), `386 ms` wall |
| `mcp-diet slim --live --dry-run` → `swarm-forge mcp` | **`1,000 → 1,000` tok (`0` bloat)** | Already compact schema (`393 ms` wall); CLI stub est. `80–120` tok/turn (`-88%` to `-92%`) |
| `mcp-diet diff` (sample v1 → v2) | **`2,400 → 896` tok (`-62.7%`)** | Grade `C → A`, `-$22.56/mo` uncached / `-$2.66/mo` cached |
| `QuickCap` `FrozenDictionary` lookup | **`12,098 ops/ms`** | 50,000 lookups in `4.133 ms` (`EN/TR/DE` localization) |
| `QuickCap` `[GeneratedRegex]` + `SearchValues` | **`205.7 ops/ms` · `133.4 ops/ms`** | `ParseFfmpegProbeOutput` `48.607 ms` / `FormatFileName` `74.953 ms` (10k ops) |
| `QuickCap` `StereoFloatRingBuffer` | **`52,112.6 MB/s`** | `366.2 MB` R/W in `7.027 ms`; startup working set `39.14 MB` |

### Stack

`C# / .NET 8` · `WinForms` · `FFmpeg` · `NAudio` · `xUnit` · `Python 3.11+` · `PyYAML` · `MCP` · `pytest` · `Ruff` · `GitHub Actions`
