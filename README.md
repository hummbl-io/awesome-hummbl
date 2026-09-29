<div align="center">

# Awesome HUMMBL [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of HUMMBL open-source infrastructure, packages, and resources for governed agent fleets.

*Structured thinking at fleet scale. One operator, governed agents, any domain.*

</div>

---

## Contents

- [What is HUMMBL?](#what-is-hummbl)
- [Repositories](#repositories)
- [PyPI Packages](#pypi-packages)
- [Awesome Lists](#awesome-lists)
- [Websites](#websites)
- [Contributing](#contributing)
- [License](#license)

---

## What is HUMMBL?

**HUMMBL** = **H**ighly **U**seful **M**ental **M**odel **B**ase **L**anguage.

HUMMBL is open-source infrastructure for governed agent fleets: a coordination bus, governance primitives (kill switches, circuit breakers, delegation tokens, verifiable receipts), executable mental models (Base120), and a cognition layer that runs inside your Python environment.

Base120 — 120 reasoning operators across 6 transformation families (Perspective, Inversion, Composition, Decomposition, Recursion, Systems) — is the substrate those governance primitives sit on.

Everything on this list is publicly accessible. See [Contributing](#contributing) for inclusion criteria.

---

## Repositories

Public repositories under [hummbl-io](https://github.com/hummbl-io):

- [oss](https://github.com/hummbl-io/oss) - HUMMBL open-source monorepo — governance primitives for AI agent fleets: kill switches, circuit breakers, cost governors, coordination bus, and Base120 mental models. ![Stars](https://img.shields.io/github/stars/hummbl-io/oss)
- [agent-skills](https://github.com/hummbl-io/agent-skills) - 1,283 curated, open-source skills for Claude Code, Cursor, Codex, and Antigravity. ![Stars](https://img.shields.io/github/stars/hummbl-io/agent-skills)
- [nakedagent](https://github.com/hummbl-io/nakedagent) - A coding agent with zero runtime dependencies. Ollama-backed, stdlib-only Python. ![Stars](https://img.shields.io/github/stars/hummbl-io/nakedagent)
- [hummbl-clp](https://github.com/hummbl-io/hummbl-clp) - HUMMBL Cognitive Ledger Protocol. ![Stars](https://img.shields.io/github/stars/hummbl-io/hummbl-clp)
- [hummbl-broadcast](https://github.com/hummbl-io/hummbl-broadcast) - 24/7 AI-generated video broadcast pipeline for HUMMBL. ![Stars](https://img.shields.io/github/stars/hummbl-io/hummbl-broadcast)

## PyPI Packages

Live packages published from the `oss` monorepo:

| Package | Install | Description |
|---------|---------|-------------|
| [hummbl-governance](https://pypi.org/project/hummbl-governance/) | `pip install hummbl-governance` | Governance primitives for AI agent orchestration — kill switch, circuit breaker, delegation tokens, verifiable receipts |
| [base120](https://pypi.org/project/base120/) | `pip install base120` | 120 reasoning operators for structured thinking — stdlib-only Python |
| [hummbl](https://pypi.org/project/hummbl/) | `pip install hummbl` | Structured reasoning framework for AI agents |
| [hummbl-kernel](https://pypi.org/project/hummbl-kernel/) | `pip install hummbl-kernel` | Orchestration kernel with security and compliance enforcement |
| [hummbl-bus](https://pypi.org/project/hummbl-bus/) | `pip install hummbl-bus` | Secure append-only TSV coordination bus for multi-agent systems |
| [hummbl-tuples](https://pypi.org/project/hummbl-tuples/) | `pip install hummbl-tuples` | HUMMBL Typed Tuples governance model |
| [hummbl-bif](https://pypi.org/project/hummbl-bif/) | `pip install hummbl-bif` | Batch Ingestion Framework for technical knowledge acquisition |
| [hummbl-cognition](https://pypi.org/project/hummbl-cognition/) | `pip install hummbl-cognition` | Cognitive Ledger Protocol (CLP) and Open Brain server |
| [governed-compression](https://pypi.org/project/governed-compression/) | `pip install governed-compression` | Governed vector and KV-cache compression |

## Awesome Lists

The HUMMBL `awesome-*` curated list series:

- [awesome-stdlib](https://github.com/hummbl-io/awesome-stdlib) - Python standard-library patterns and verified zero-dependency recipes. ![Stars](https://img.shields.io/github/stars/hummbl-io/awesome-stdlib)
- awesome-python-reasoning - Python libraries and tools for structured reasoning and mental models (in staging, not yet public).
- awesome-mental-models - Mental models, cognitive frameworks, and thinking tools (in staging, not yet public).

## Websites

- [hummbl.io](https://hummbl.io) - HUMMBL public site.

---

## Contributing

Contributions are welcome — read the [contribution guidelines](CONTRIBUTING.md) before submitting a pull request. The one hard rule: **entries must link to publicly accessible artifacts only.**

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors of this list have waived all copyright and related or neighboring rights to this work.

---

## Author

**Reuben Bowlby** — Founder, [HUMMBL](https://github.com/hummbl-io)

- GitHub: [@hummbl-io](https://github.com/hummbl-io)
- X/Twitter: [@ReubenBowlby](https://x.com/ReubenBowlby)
- Website: [hummbl.io](https://hummbl.io)
