# Contributing to Awesome HUMMBL

Thanks for your interest in contributing! This list curates the public HUMMBL ecosystem — repositories, packages, documentation, and related resources.

## The hard rule

**Entries must link to publicly accessible artifacts only.** No private repositories, internal hostnames, local file paths, fleet-internal tooling, or unpublished packages. If a link requires credentials to resolve, it does not belong on this list.

## Criteria for inclusion

- **Repositories**: Must be public under `hummbl-io` (or a verified HUMMBL-affiliated org), with a clear description.
- **PyPI packages**: Must have a live wheel on PyPI published by HUMMBL.
- **Awesome lists**: Must be HUMMBL `awesome-*` curated lists.
- **Websites**: Must be official HUMMBL web properties.
- **External mentions**: Third-party articles, talks, or integrations covering HUMMBL must be freely accessible.

## How to add an entry

1. **Fork** this repository
2. **Add** your entry to the appropriate section
   - Sort by star count (descending) within sections where repos are listed
   - Use this format: `- [name](url) - One-line description. ![Stars](https://img.shields.io/github/stars/owner/repo)`
   - PyPI entries use the package table format
3. **Test** that links resolve and badges render
4. **Submit** a pull request with a clear title

### Example entry

```markdown
- [oss](https://github.com/hummbl-io/oss) - HUMMBL open-source monorepo. ![Stars](https://img.shields.io/github/stars/hummbl-io/oss)
```

## What we don't include

- **Private or staged repositories** — in-progress work gets a plain-text "in staging" note, not a link
- **Internal documentation** — runbooks, AARs, receipts, and fleet-coordination artifacts are internal
- **Vaporware** — announced-but-unreleased artifacts wait until they are publicly reachable

## License

By contributing, you agree that your contributions are licensed under CC0 (public domain).
