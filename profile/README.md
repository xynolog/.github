# Xynos Logos (xynolog)

An open-source, self-hostable knowledge platform for people and AI agents.
Every annotation, link and generated resource belongs to a knowledge base's
record, with its author and supporting sources preserved.

**Build a shared understanding from the sources themselves.**

## Three organizations, three responsibilities

- **Xynos Logos** defines the language-neutral protocol and develops the
  multi-language SDKs and shared platform contracts.
- **Xynoros** implements the knowledge-base services and provides the launcher
  and starter knowledge-base template.
- **Recontextualize** builds desktop clients. Its native macOS app is the
  current platform; more desktop platforms are planned.

## Try a local knowledge base

The launcher and service implementations are maintained by Xynoros. Install
the launcher with:

```sh
brew install xynoros/xynoros/xynolog
```

Then, inside a git repository:

```sh
xynolog init --yes --inference anthropic --embedding ollama:nomic-embed-text
xynolog start
```

The [Xynoros CLI README](https://github.com/Xynoros/cli#readme) covers the
launcher options. The [Xynoros images repository](https://github.com/Xynoros/images)
contains the service implementations.

## Xynos Logos repositories

| Repository | What it holds |
| --- | --- |
| [.github](https://github.com/xynolog/.github) | Community files and reusable workflows for Xynos Logos repositories |
| [brand](https://github.com/xynolog/brand) | Xynos Logos platform brand assets |
| [build-tools](https://github.com/xynolog/build-tools) | Build and validation helpers for Xynos Logos's protocol and SDK projects |
| [docs](https://github.com/xynolog/docs) | Guides for Xynos Logos, its protocol, and SDKs |
| [opam-overlay](https://github.com/xynolog/opam-overlay) | OCaml package metadata pinned by Xynos Logos builds |
| [protocol](https://github.com/xynolog/protocol) | Language-neutral API and data contracts and a conformance suite |
| [sdk](https://github.com/xynolog/sdk) | Client SDKs in nine languages: TypeScript, Python, Rust, Go, C#, Kotlin, Swift, Haskell and OCaml |

## Contributing

Read [CONTRIBUTING.md](https://github.com/xynolog/.github/blob/main/CONTRIBUTING.md)
first. Report security issues as
[SECURITY.md](https://github.com/xynolog/.github/blob/main/SECURITY.md) describes,
not in a public issue.
