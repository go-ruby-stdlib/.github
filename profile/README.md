<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-stdlib/brand/main/social/go-ruby-stdlib-stdlib.png" alt="go-ruby-stdlib" width="640"></p>

<h1 align="center">go-ruby-stdlib</h1>
<p align="center"><strong>One pure-Go, CGO-free import for the whole MRI-compatible Ruby standard library.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-stdlib.github.io/">Website</a> ·
  📦 <a href="https://github.com/go-ruby-stdlib/stdlib">Aggregate module</a>
</p>

<p align="center">
  <a href="https://github.com/go-ruby-stdlib/stdlib/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

**go-ruby-stdlib** is the capstone that aggregates the entire go-ruby-\* ecosystem — the pure-Go, no-cgo reimplementations of Ruby's standard library (`set`, `csv`, `date`, `json`, `digest`, `uri`, `matrix`, `prime`, `resolv`, `rexml`, and the rest) — behind **one import**. Pull in [`github.com/go-ruby-stdlib/stdlib`](https://github.com/go-ruby-stdlib/stdlib) and you get the whole MRI-compatible standard library, differential-tested against reference Ruby, with zero C dependencies and a static binary by default.

Each library lives in its own `go-ruby-*` org and is developed, tested, and released independently; this org ties them together into a single, coherent module — the same backends `rbgo` binds into [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby).

## Start here

| | |
|---|---|
| 🌐 **Portal** | [go-ruby-stdlib.github.io](https://go-ruby-stdlib.github.io/) — the ecosystem index |
| 📦 **Aggregate module** | [`github.com/go-ruby-stdlib/stdlib`](https://github.com/go-ruby-stdlib/stdlib) — the whole stdlib in one import |
| 🎨 **Brand** | [brand](https://github.com/go-ruby-stdlib/brand) — logos and assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by default.
- **One import, whole stdlib.** Aggregates the independently-released `go-ruby-*` modules into a single dependency.
- **MRI byte-exact.** Every member is validated by a differential oracle against the reference `ruby` binary.
- **Standalone & reusable.** No dependency on the Ruby runtime; `rbgo` binds these modules, not the reverse.
- **100% test coverage** is the target, enforced as a CI gate across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le, s390x).

BSD-3-Clause.
