# PRAXO-CORE OCaml 0.22.0

PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed OCaml AI agent framework.

Source version: `0.22.0` (from `VERSION`).
opam package: `praxo-core`. Registry status: NOT published; publication pending.
Source availability is not registry publication; staging alone does not establish opam availability.

Independent OCaml runtime with an optional process plugin host.
Provider HTTP transport is caller-owned; no HTTP client or credentials are bundled.

## Get Started

Requires OCaml >= 4.14, Dune >= 3.0, and its matching C compiler; tests run in bytecode mode.
From this standalone source directory:

```sh
opam install . --with-test
```

Use `(libraries praxo-core)` and module `Praxo_core`.
See `PROVENANCE.json` for source HEAD and actual input hashes;
the canonical tag reference `ocaml/v0.22.0` does not certify packaged bytes.

- [Canonical tag reference](https://github.com/axisvela/praxo-core/tree/ocaml/v0.22.0)
- [Split development repository](https://github.com/axisvela/praxo-core-ocaml)
- [Documentation](https://axisvela.github.io/praxo-core/languages/ocaml/)
- [Coding agents](https://axisvela.github.io/praxo-core/getting-started/coding-agents/)
- [Examples](https://github.com/axisvela/praxo-core/tree/main/language/ocaml/examples)
- [Security](https://github.com/axisvela/praxo-core/blob/main/SECURITY.md)

## Scenario Tutorials

- [OCaml tutorials](https://github.com/axisvela/praxo-core/tree/main/language/ocaml/Tutorial): bounded teaching slices; read each README for scope and checks.
- [Tutorial catalog](https://axisvela.github.io/praxo-core/getting-started/tutorial-catalog/)

## Reference Applications

No accepted end-to-end OCaml reference application is recorded yet.
See the [portfolio](https://axisvela.github.io/praxo-core/project/planning/roadmap/).

## Boundaries

Source staging is not registry publication, live-provider verification, or production acceptance.
Policy hooks are not sandbox isolation; checkpoints are not external transactions or exactly-once execution.

## Community

- [Discussions](https://github.com/axisvela/praxo-core/discussions)
- [Issues](https://github.com/axisvela/praxo-core/issues)
- [Documentation](https://axisvela.github.io/praxo-core/)
