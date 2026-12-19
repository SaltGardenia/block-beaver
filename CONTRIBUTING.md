# Contributing to Block Beaver

Thanks for helping improve Block Beaver. The project is early and the [public roadmap](ROADMAP.md) describes its current direction and planned work. Please open an issue before a large change so the approach can be discussed.

Use [Working in blocks](docs/BLOCK_WORKFLOW.md) to define a feature boundary and carry it through implementation, checks, and review.

## First contribution

- Browse [good first issues](https://github.com/sirnax/block-beaver/labels/good%20first%20issue) and [help wanted issues](https://github.com/sirnax/block-beaver/labels/help%20wanted). Ask in the issue before starting if the proposed scope is unclear.
- Documentation, minimal reproductions, accessible UI improvements and targeted tests are welcome.
- For new families, rules, public APIs or graph schema changes, discuss the design before undertaking a large implementation.

## Set up

1. Fork the repository, clone your fork and create a branch from `main`. You do not need collaborator or write access.
2. Install Node.js 22.18 or newer and Git.
3. Run `npm ci`.
4. Run `npm run check` before sending a pull request.

Use a small fixture repository or a temporary directory for tests that write `.blocks/` data. The TeaCake repository is a read-only reference; contributions must not depend on it being present. Add a focused test when changing the scanner, graph contract, roadmap state, patch validation, worker authorization, or other behavior with a regression risk.

## Pull requests

- Keep each pull request focused. Explain the behavior, why it matters, and how you tested it.
- Describe any graph schema or manifest compatibility impact.
- Avoid committing generated worktrees, credentials, private repository content, or personal absolute paths.
- Add a changelog entry for user visible changes.
- Open a pull request from your fork against `main`. Maintainers review code, workflow changes and CI results before merging. A passing check is not approval to merge.
- If you use AI coding tools, review and understand the resulting changes, verify tests yourself, and do not submit material or private source you are not authorised to share.
- Do not run code from unfamiliar forks on your normal development machine. Use disposable environments without secrets, and follow [SECURITY.md](SECURITY.md).

By submitting a contribution, you agree to license it under [Apache-2.0](LICENSE). Make sure you have the right to contribute any code or assets you submit.
