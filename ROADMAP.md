# Block Beaver roadmap

Block Beaver is an open-source, local-first toolkit for understanding and checking the architecture of JavaScript, TypeScript and React projects.

TypeScript checks the types in our code. We want Block Beaver to make the structure around that code explicit and checkable too: which files belong together, which dependencies are permitted, what a change affects, and whether the implementation still satisfies its architectural contracts. We call this **architectural type safety**.

This is a development direction, not a claim of complete static analysis or a security boundary. The roadmap is ordered by outcomes rather than promised release dates. Feedback and reproducible examples from other codebases will help determine priorities.

## What exists today — v0.8.0

| Capability | Available now |
| --- | --- |
| Understand the code | Local JS, JSX, TS, TSX and related-extension scanner using the TypeScript parser and resolver. File, symbol, import and React relationships have source evidence. Multi-app projects, aliases and workspace links are supported. |
| Visualise the architecture | Generated HTML/JSON live maps, project and family views, reachability, history, unused and removed blocks, custom skins, and embeddable snapshots. |
| Define architectural contracts | Optional project-defined typed families, manifests, schemas, ownership, typed links, cross-family checks, generated registries and indexes, scaffolding, and a small runtime kernel. |
| Check architectural drift | Audit rules for configuration, manifests, family validity, undeclared links, output freshness, coverage and resolution ratchets, exceptions and review receipts. Strict resolution and receipt enforcement are configurable. |
| Make bounded changes | Plan, propose, check, review, approve and integrate scoped changes with Git worktrees, source hashes and a recorded event ledger. |
| Integrate with existing tools | Local CLI, managed editor guidance and hooks, staged and CI audits, ESLint support, and install/upgrade/uninstall with dry-run and managed-region protection. |

[Release v0.8.0](https://github.com/sirnax/block-beaver/releases/tag/v0.8.0) · [npm package](https://www.npmjs.com/package/block-beaver) · [README](README.md) · [Implementation and publication evidence](docs/tasks/2026-10-03-block-beaver-0.8.0-plan.md)

The 0.8.0 release record reports 619 passing tests at its candidate commit and successful packed-package, live-editor and browser checks. Those are historical release results, not a new test run.

## Next: make v0.8 usable by someone who has never seen it

**Outcome:** a developer can get from a fresh checkout to a useful map and a failing/passing architecture check without needing to ask the maintainer how the system works.

- [ ] Publish a small, standalone example repository or fixture with a React UI, service, shared code and optional typed families. Demonstrate a real violation and its fix; use no private application source.
- [ ] Provide a short visual demo and a five-minute tutorial covering scan, install preview, map, audit and uninstall. Make clear which commands write project files.
- [ ] Add progressive onboarding: start with observation, then opt into contracts and CI enforcement. Explain coverage, resolver limitations, receipt modes and existing editor behaviour.
- [ ] Try the published package on at least three structurally different public JS/TS projects, including a monorepo. Record false positives, setup friction, scan timings and reproducible defects.
- [ ] Confirm a first-time external contribution can pass required checks and be reviewed without granting write access.
- [ ] Address small adoption bugs and review pending dependency updates. Complete the [launch checklist](docs/SHOW_HN_CHECKLIST.md).

## Following: architecture rules as a first-class developer experience

**Outcome:** architecture constraints are as routine to check as type errors or lint findings.

- [ ] Define a concise, versioned policy interface for observed dependencies across blocks, modules, layers and apps. Start with forbidden/allowed edges, dependency direction, circular dependency detection and package public-entry boundaries.
- [ ] Build on existing typed families, `checkAll`, config-level checks and the audit engine; extend the core instead of building a second rule system. Provide opt-in presets, not mandatory project layouts.
- [ ] Add stable rule identifiers, severity, source evidence, remediation and documented exceptions with rationale and expiry. Preserve existing baseline semantics and prevent accidental weakening of policy in a change.
- [ ] Differentiate evidenced relationships from unresolved, inferred and runtime-only ones; show what a passing audit actually covers.
- [ ] Provide a focused test fixture for every new rule, both allowed and prohibited examples; preserve existing graph and generated outputs where new features are not configured.

## Then: understand changes before integration

**Outcome:** a developer or coding agent can see the direct and transitive effects of a proposed change, before it reaches the main branch.

- [ ] Compute graph and contract differences against a Git base and distinguish new, removed and changed edges.
- [ ] Display direct dependants, transitive dependants, cross-family and cross-app impacts, and the evidence behind each result. Distinguish possible impact from proof of broken behaviour.
- [ ] Produce structured, machine-readable diagnostics and a concise CI summary. Explore editor diagnostics and pull-request annotations without giving contributors privileged CI tokens.
- [ ] Offer a bounded change preview that links proposed files, affected contracts and relevant verification commands. Require human approval and do not imply test selection proves correctness.
- [ ] Improve incremental scanning, large-repository performance and deterministic cache invalidation with published, reproducible benchmark fixtures.

## Longer term: architecture tooling for larger teams

**Outcome:** architectural contracts remain useful across project sizes, editors and potentially languages.

- [ ] Stabilise the graph, policy and plugin interfaces; publish compatibility and migration guidance ahead of a 1.0 release.
- [ ] Explore richer resolution for dynamic imports, framework conventions, re-exports and non-JS assets; document confidence and unsupported cases.
- [ ] Design a trust-aware static inspection mode for unfamiliar repositories that never executes project-provided contracts, loaders, generators, adapters or verification commands. Assess isolation options separately for executable checks.
- [ ] Evaluate additional language adapters only after the existing graph semantics and plugin contract are stable.
- [ ] Explore editor and agent integrations on the same local graph and audit API. Keep core checks usable without an AI service, cloud account or network dependency after installation.

## Design principles

- Observe first; opt into enforcement at the project's own pace.
- Evidence for every reported relationship; no pretending that static analysis observes all runtime behaviour.
- Domain-neutral contracts, compatible migration paths, deterministic generated output and local ownership.
- Human-reviewed changes with explicit scope and CI validation. Worktrees are not security sandboxes.
- Keep the install reversible and preserve user-owned configuration.

## Contribute

Start with [good first issues](https://github.com/sirnax/block-beaver/labels/good%20first%20issue), [help wanted issues](https://github.com/sirnax/block-beaver/labels/help%20wanted), or [Discussions](https://github.com/sirnax/block-beaver/discussions). Small public reproductions and feedback from real projects are as useful as new features. Please discuss larger API or policy changes before implementing them.

Read [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). The previous implementation roadmap and release evidence remain in [ROADMAP-HISTORY.md](ROADMAP-HISTORY.md).
