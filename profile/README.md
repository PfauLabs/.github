# Pfau Labs

Independent engineering lab building high-performance simulation engines, creative tools, and interactive virtual worlds.

## Whole-program linters

Deterministic, compiler-backed linters that catch AI slop across modules — dead code, hollow wrappers, overwide contracts, write-only state, semantic clones, and async/test traps.

| Tool | Language | Frontend | Install |
| --- | --- | --- | --- |
| [**tsuka**](https://github.com/PfauLabs/tsuka) | TypeScript | Rust + type-aware AST | `brew install PfauLabs/tap/tsuka` |
| [**korsai**](https://github.com/PfauLabs/korsai) | Rust | `rustc_driver` | `brew install PfauLabs/tap/korsai` |
| [**kotachi**](https://github.com/PfauLabs/kotachi) | Kotlin | Kotlin Analysis API (K2) | `id("io.pfaulabs.kotachi")` · `brew install PfauLabs/tap/kotachi` |
| [**jakiri**](https://github.com/PfauLabs/jakiri) | Java | `jdk.compiler` (`JavacTask`) | `id("io.pfaulabs.jakiri")` · `brew install PfauLabs/tap/jakiri` |

Agent skills for Claude Code, Codex, and Antigravity live in [**agent-plugins**](https://github.com/PfauLabs/agent-plugins). Browse all repos in the suite via [`topic:deslop`](https://github.com/orgs/PfauLabs/repositories?q=topic:deslop).
