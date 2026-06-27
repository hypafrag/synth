# Repository structure

synth is split across four git repositories: a development "superrepo" that holds the
documentation and a Cargo workspace, plus one repository per shipped component. The
component repos are wired into the dev repo as git submodules.

```mermaid
flowchart LR
  subgraph dev["synth — dev repo"]
    ws["Cargo workspace<br/>+ patch"]
    core["synth-core<br/>(submodule)"]
    cli["synth-cli<br/>(submodule)"]
    ui["synth-ui<br/>(submodule)"]
  end

  cli -->|depends on| core
  ui -->|depends on| core
  ws -.->|"patch: git dep to local path"| core
```

## Repositories

| Repo | Remote | Contents |
|------|--------|----------|
| synth (dev) | `git@github.com:hypafrag/synth.git` | docs + Cargo workspace; submodules below |
| synth-core | `git@github.com:hypafrag/synth-core.git` | core library; bundles a build-time proc-macro sub-crate `synth-macros` (path dep), no other internal deps |
| synth-cli | `git@github.com:hypafrag/synth-cli.git` | CLI front-end; depends on synth-core |
| synth-ui | `git@github.com:hypafrag/synth-ui.git` | visual authoring tool; depends on synth-core |

All four repos are on branch `master`.

## Layout

```
synth/                       dev repo
  Cargo.toml                 workspace members: the 3 submodules + synth-core/synth-macros; patches synth-core to a local path
  Cargo.lock                 committed — locks the dev environment for reproducible builds
  docs/architecture/         these design docs
  synth-core/   (submodule)
    synth-macros/            proc-macro sub-crate (#[derive(SynthModuleParams)]); path dep of synth-core
  synth-cli/    (submodule)
  synth-ui/     (submodule)
```

## Crate wiring

Each component repo builds on its own. `synth-cli` and `synth-ui` declare `synth-core` as a
**git dependency**, so cloning either repo alone builds with no extra setup:

```toml
[dependencies]
synth-core = { git = "ssh://git@github.com/hypafrag/synth-core.git", branch = "master" }
```

For developing all three together, the dev repo's workspace overrides that git dependency
with the local submodule via `[patch]`:

```toml
[workspace]
members = ["synth-core", "synth-core/synth-macros", "synth-cli", "synth-ui"]

[patch."ssh://git@github.com/hypafrag/synth-core.git"]
synth-core = { path = "synth-core" }
```

`synth-macros` lives **inside** the `synth-core` repo (a path dependency), so a standalone clone of
`synth-core` builds it with no extra setup; the dev workspace just lists it as a member too.

So building anywhere inside the dev repo uses the local `synth-core` sources — edit any
crate and rebuild, with no commit or push. A standalone clone of a component repo has no
parent workspace, so it uses the git dependency as written.

Two rules this relies on:

- The `[patch]` key string must match the dependency's git URL exactly.
- A component manifest never uses a committed `path` dependency on `synth-core` (the path
  would not exist in a standalone clone); the path redirect lives only in the dev workspace.

## Getting started

```
git clone --recurse-submodules git@github.com:hypafrag/synth.git
cd synth
cargo build      # builds all three crates against local sources
```

After a plain clone, fetch the submodules with `git submodule update --init`.
