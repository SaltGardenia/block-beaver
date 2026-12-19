# Security policy

Block Beaver reads local source code and can run project supplied verification commands in a Git worktree. The optional worker can create roadmap files and worktrees. Treat a scanned repository and its configuration as trusted local input. Architectural checks are not a security guarantee.

## Report a vulnerability

Do not open a public issue for a vulnerability. Use the repository's **Report a vulnerability** option under **Security → Advisories** on GitHub. Include the affected version or commit, steps to reproduce, the impact, and a suggested fix if available. Do not include secrets or private source code in the report. The maintainer will acknowledge and triage reports through the advisory thread.

If the reporting option is unavailable, contact the maintainer through the private contact method on their GitHub profile.

## Supported versions

Security fixes target the latest published minor release line (currently `0.8.x`) and the `main` branch. Earlier development snapshots are not maintained separately.

## Local use boundary

- The visual console and worker bind to loopback and are for trusted local use only. Do not expose them through a public proxy or tunnel.
- Use a random worker token of at least 16 characters. Do not commit it or pass it to untrusted processes.
- `check` executes verification commands declared by a proposal. Review those commands and the proposed patch before running it.
- An agent adapter is a local executable. Run only adapters you trust; it receives source content from its declared scope.
- Project-defined contracts, manifests, custom loaders, generators, checks and scaffolds can execute code. Family loader child processes and Git worktrees are process and working-copy isolation, not security sandboxes. Do not run Block Beaver over untrusted repositories or unreviewed pull requests on a machine with valuable files or credentials.
- For untrusted contributions, inspect changes as text first. Run tests in disposable, least-privilege environments without production credentials, sensitive source or tokens. Do not run fork code in a privileged CI context.
- Generated graphs and views can contain source evidence, file paths and repository structure. Review their contents before sharing them outside the project.
