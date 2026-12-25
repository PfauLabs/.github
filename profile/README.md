# Pfau Labs

Independent engineering lab building developer tools, simulation engines, and virtual worlds. [pfaulabs.io](https://pfaulabs.io)

## Whole-program linters

Five linters backed by each language's compiler or type checker, with no LLMs involved. They load the whole workspace and its tests into one call graph to find code that only tests call, helpers duplicated across packages, write-only fields, and cross-module bugs.

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/PfauLabs/korsai"><img src="https://raw.githubusercontent.com/PfauLabs/korsai/main/assets/banner.jpg" alt="korsai: Rust linter" /></a>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/PfauLabs/gokage"><img src="https://raw.githubusercontent.com/PfauLabs/gokage/main/assets/banner.jpg" alt="gokage: Go linter" /></a>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="33.3%" align="center">
      <a href="https://github.com/PfauLabs/tsuka"><img src="https://raw.githubusercontent.com/PfauLabs/tsuka/main/assets/banner.jpg" alt="tsuka: TypeScript linter" /></a>
    </td>
    <td width="33.3%" align="center">
      <a href="https://github.com/PfauLabs/kotachi"><img src="https://raw.githubusercontent.com/PfauLabs/kotachi/main/assets/banner.jpg" alt="kotachi: Kotlin linter" /></a>
    </td>
    <td width="33.3%" align="center">
      <a href="https://github.com/PfauLabs/jakiri"><img src="https://raw.githubusercontent.com/PfauLabs/jakiri/main/assets/banner.jpg" alt="jakiri: Java linter" /></a>
    </td>
  </tr>
</table>

| Tool | Language | Frontend | Release | Install |
| --- | --- | --- | --- | --- |
| [**korsai**](https://github.com/PfauLabs/korsai) | Rust | `rustc_driver` | [![korsai release](https://img.shields.io/github/v/release/PfauLabs/korsai?style=flat-square&color=ea580c&label=)](https://github.com/PfauLabs/korsai/releases/latest) | `brew install PfauLabs/tap/korsai` |
| [**tsuka**](https://github.com/PfauLabs/tsuka) | TypeScript | `tsrs` (TypeScript 7) | [![tsuka npm](https://img.shields.io/npm/v/@pfaulabs/tsuka?style=flat-square&color=0284c7&label=)](https://www.npmjs.com/package/@pfaulabs/tsuka) | `npx @pfaulabs/tsuka` |
| [**kotachi**](https://github.com/PfauLabs/kotachi) | Kotlin | Kotlin K2 Analysis API | [![kotachi release](https://img.shields.io/github/v/release/PfauLabs/kotachi?style=flat-square&color=7f52ff&label=)](https://github.com/PfauLabs/kotachi/releases/latest) | `id("io.pfaulabs.kotachi")` · `brew install PfauLabs/tap/kotachi` |
| [**jakiri**](https://github.com/PfauLabs/jakiri) | Java | `javac` (`jdk.compiler`) | [![jakiri release](https://img.shields.io/github/v/release/PfauLabs/jakiri?style=flat-square&color=ea580c&label=)](https://github.com/PfauLabs/jakiri/releases/latest) | `id("io.pfaulabs.jakiri")` · `brew install PfauLabs/tap/jakiri` |
| [**gokage**](https://github.com/PfauLabs/gokage) | Go | `go/types` + `go/ssa` | [![gokage release](https://img.shields.io/github/v/release/PfauLabs/gokage?style=flat-square&color=00ADD8&label=)](https://github.com/PfauLabs/gokage/releases/latest) | `go install github.com/PfauLabs/gokage@latest` · `brew install PfauLabs/tap/gokage` |

Every tool has a `fix` subcommand that checks its edits with the compiler before writing them, plus GitHub Actions, baseline files, and SARIF output. Shared JVM models for jakiri and kotachi live in [deslop-jvm-core](https://github.com/PfauLabs/deslop-jvm-core), and CLI formulae are maintained in [homebrew-tap](https://github.com/PfauLabs/homebrew-tap). Browse all linter repos via [`topic:deslop`](https://github.com/orgs/PfauLabs/repositories?q=topic:deslop).

## Coding agents

Use the [`deslop-linters`](https://github.com/PfauLabs/linters-agent-plugins) plugin if you want Claude Code, Codex, or Antigravity to run the linters as they edit code:

```bash
# Claude Code
claude plugin install deslop-linters --marketplace PfauLabs/linters-agent-plugins

# Codex
codex plugin marketplace add PfauLabs/linters-agent-plugins && codex plugin add deslop-linters@deslop-linters

# Antigravity
agy plugin install https://github.com/PfauLabs/linters-agent-plugins
```

Run `/deslop-linters:setup` (`$deslop-linters:setup` in Codex) inside a repo and the agent will pick the right tools for the languages it finds.

## More projects

| Project | Stack | What it does |
| --- | --- | --- |
| [**chugun**](https://github.com/PfauLabs/chugun) [![chugun release](https://img.shields.io/github/v/release/PfauLabs/chugun?style=flat-square&color=c9461e&label=)](https://github.com/PfauLabs/chugun/releases/latest) | Rust | `rustc` wrapper that shares compiled crates across git worktrees via copy-on-write clones (`brew install PfauLabs/tap/chugun`) |
| [**mcrs**](https://github.com/PfauLabs/mcrs) | Rust · Bevy ECS | Minecraft Java Edition server and client written from scratch in Rust |
