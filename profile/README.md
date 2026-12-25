# Pfau Labs

Independent engineering lab building developer tools, simulation engines, and virtual worlds. [pfaulabs.io](https://pfaulabs.io)

## Whole-program linters

Five linters backed by each language's compiler or type checker, with no LLMs involved. They load the whole workspace and its tests into one call graph to find code that only tests call, helpers duplicated across packages, write-only fields, and cross-module bugs.

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/PfauLabs/korsai"><img src="https://raw.githubusercontent.com/PfauLabs/PfauLabs.github.io/main/public/projects/korsai.jpg" alt="korsai: Rust linter" /></a>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/PfauLabs/tsuka"><img src="https://raw.githubusercontent.com/PfauLabs/PfauLabs.github.io/main/public/projects/tsuka.jpg" alt="tsuka: TypeScript linter" /></a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="33.3%" align="center">
      <a href="https://github.com/PfauLabs/gokage"><img src="https://raw.githubusercontent.com/PfauLabs/.github/main/profile/assets/gokage.jpg" alt="gokage: Go linter" /></a>
    </td>
    <td width="33.3%" align="center">
      <a href="https://github.com/PfauLabs/kotachi"><img src="https://raw.githubusercontent.com/PfauLabs/PfauLabs.github.io/main/public/projects/kotachi.jpg" alt="kotachi: Kotlin linter" /></a>
    </td>
    <td width="33.3%" align="center">
      <a href="https://github.com/PfauLabs/jakiri"><img src="https://raw.githubusercontent.com/PfauLabs/PfauLabs.github.io/main/public/projects/jakiri.jpg" alt="jakiri: Java linter" /></a>
    </td>
  </tr>
</table>

| Tool | Language | Frontend | Release | Install |
| --- | --- | --- | --- | --- |
| [**korsai**](https://github.com/PfauLabs/korsai) | Rust | `rustc_driver` | [![korsai release](https://img.shields.io/github/v/release/PfauLabs/korsai?style=flat-square&color=ea580c&label=)](https://github.com/PfauLabs/korsai/releases/latest) | `brew install PfauLabs/tap/korsai` |
| [**tsuka**](https://github.com/PfauLabs/tsuka) | TypeScript | `tsrs` (TypeScript 7) | [![tsuka npm](https://img.shields.io/npm/v/@pfaulabs/tsuka?style=flat-square&color=0284c7&label=)](https://www.npmjs.com/package/@pfaulabs/tsuka) | `npx @pfaulabs/tsuka` |
| [**gokage**](https://github.com/PfauLabs/gokage) | Go | `go/types` + `go/ssa` | [![gokage release](https://img.shields.io/github/v/release/PfauLabs/gokage?style=flat-square&color=00ADD8&label=)](https://github.com/PfauLabs/gokage/releases/latest) | `go install github.com/PfauLabs/gokage@latest` · `brew install PfauLabs/tap/gokage` |
| [**kotachi**](https://github.com/PfauLabs/kotachi) | Kotlin | Kotlin K2 Analysis API | [![kotachi release](https://img.shields.io/github/v/release/PfauLabs/kotachi?style=flat-square&color=7f52ff&label=)](https://github.com/PfauLabs/kotachi/releases/latest) | `id("io.pfaulabs.kotachi")` · `brew install PfauLabs/tap/kotachi` |
| [**jakiri**](https://github.com/PfauLabs/jakiri) | Java | `javac` (`jdk.compiler`) | [![jakiri release](https://img.shields.io/github/v/release/PfauLabs/jakiri?style=flat-square&color=ea580c&label=)](https://github.com/PfauLabs/jakiri/releases/latest) | `id("io.pfaulabs.jakiri")` · `brew install PfauLabs/tap/jakiri` |

Every tool has a `fix` subcommand that checks its edits with the compiler before writing them, plus GitHub Actions, baseline files, and SARIF output. Shared JVM models for jakiri and kotachi live in [deslop-jvm-core](https://github.com/PfauLabs/deslop-jvm-core), and CLI formulae are maintained in [homebrew-tap](https://github.com/PfauLabs/homebrew-tap). Browse all linter repos via [`topic:deslop`](https://github.com/orgs/PfauLabs/repositories?q=topic:deslop).

<details>
<summary><b>Coding agents:</b> install the <code>deslop-linters</code> plugin for Claude Code, Codex, and Antigravity</summary>

<br>

The [`deslop-linters`](https://github.com/PfauLabs/linters-agent-plugins) plugin lets agents detect project languages, install the right linters via `/deslop-linters:setup` (`$deslop-linters:setup` in Codex), and run checks after code changes:

```bash
# Claude Code
claude plugin install deslop-linters --marketplace PfauLabs/linters-agent-plugins

# Codex
codex plugin marketplace add PfauLabs/linters-agent-plugins && codex plugin add deslop-linters@deslop-linters

# Antigravity
agy plugin install https://github.com/PfauLabs/linters-agent-plugins
```

</details>

## [chugun](https://github.com/PfauLabs/chugun)

<p>
  <a href="https://github.com/PfauLabs/chugun"><img src="https://raw.githubusercontent.com/PfauLabs/chugun/main/assets/banner.jpg" alt="chugun: one Rust build for all your git worktrees" width="840" /></a>
</p>

<p>
  <a href="https://github.com/PfauLabs/chugun/releases/latest"><img src="https://img.shields.io/github/v/release/PfauLabs/chugun?style=flat-square&color=c9461e" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-Apple%20silicon-334155?style=flat-square" alt="macOS Apple silicon">
  <img src="https://img.shields.io/badge/rustc-stable%20and%20nightly-334155?style=flat-square" alt="rustc stable and nightly">
  <a href="https://github.com/PfauLabs/chugun"><img src="https://img.shields.io/badge/license-MIT%20or%20Apache--2.0-334155?style=flat-square" alt="MIT or Apache-2.0"></a>
</p>

One Rust build shared across all your git worktrees. `chugun` wraps `rustc`, stores each compiled artifact once locally, and hands copy-on-write clones to every new worktree. On a second worktree of `helix`, `cargo test --no-run` drops from 32 s and 6.5 GB on disk to 4.1 s and 1.1 GB.

```bash
brew install PfauLabs/tap/chugun && chugun init
```

## [mcrs](https://github.com/PfauLabs/mcrs)

<p>
  <a href="https://github.com/PfauLabs/mcrs"><img src="https://raw.githubusercontent.com/PfauLabs/PfauLabs.github.io/main/public/projects/mcrs.jpg" alt="mcrs: Minecraft Java Edition in Rust on Bevy ECS" width="840" /></a>
</p>

<p>
  <a href="https://mc.rs/docs/en/start/what-is-mcrs/"><img src="https://img.shields.io/badge/docs-mc.rs-334155?style=flat-square" alt="mc.rs documentation"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.4--snapshot--7-62b47a?style=flat-square" alt="Minecraft 26.4-snapshot-7">
  <img src="https://img.shields.io/badge/Bevy-0.20-334155?style=flat-square" alt="Bevy 0.20">
  <a href="https://discord.gg/ged3nMRzwG"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=flat-square" alt="Discord"></a>
  <a href="https://github.com/PfauLabs/mcrs"><img src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-334155?style=flat-square" alt="MIT or Apache-2.0"></a>
</p>

Minecraft Java Edition server and client written in Rust on [Bevy](https://bevyengine.org) ECS. Protocol, world data, worldgen, and rendering live in standalone crates so a proxy, bot, or map tool can pull in only the layers it needs. Early development; read more at [mc.rs](https://mc.rs/docs/en/start/what-is-mcrs/).
