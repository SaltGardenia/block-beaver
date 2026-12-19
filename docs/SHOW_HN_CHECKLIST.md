# Public launch and contributor readiness

This is the checklist for introducing Block Beaver to developers outside the project. Snapshot reviewed 19 December 2026. Repository settings need to be verified live; documentation and successful CI analysis alone do not prove every protection is enabled or that there are no vulnerabilities.

## Verified repository baseline

- [x] Public repository and Apache-2.0 licence; Issues and Discussions enabled.
- [x] Contributor guide, code of conduct, security policy, support guide, CODEOWNERS, issue forms and pull request template exist.
- [x] Dependabot configuration and active CI, CodeQL and secret scan workflows; workflow action references pinned to commit SHA.
- [x] CI uses the ordinary pull request event on GitHub-hosted runners, installs dependencies with lifecycle scripts disabled and has read-only contents permissions. CodeQL has its additional security-events permission.
- [x] Active [main ruleset](https://github.com/sirnax/block-beaver/rules/23731362) requires pull requests, resolved conversations, up-to-date checks (four Linux Node configurations, macOS, Windows, dependency audit, Gitleaks and CodeQL), and blocks deletion/force pushes. No bypass actors.
- [x] The main ruleset requires zero approving reviewers and no CODEOWNERS approval: intentional for a single maintainer, not independent review enforcement.
- [x] Successful CI, CodeQL and secret scan push runs for main at `c825da7` were recorded by GitHub.
- [x] The GitHub release `v0.8.0` and its historical npm publication and smoke-test record exist.

## Before posting

- [ ] Fresh installation from npm into a disposable trusted project; confirm current registry version and integrity. Run scan, install --dry-run, install, start, audit and uninstall; note all generated and managed files.
- [ ] Publish or link a small public runnable example showing a real passing and failing architecture contract; capture a map screenshot or short demo using that fixture only.
- [ ] Review the deployed Pages layout and links at mobile and desktop widths.
- [ ] Verify private vulnerability reporting, dependency/secret scanning alerts, push protection, and security update settings directly in GitHub Settings. Review open alerts and the pending Dependabot PRs #59 and #61 before the launch.
- [ ] Confirm Actions fork workflow approval policy, read-only default token and that forks receive no repository secrets or write tokens. Never grant outside contributors write access merely to get a check running. Test a non-maintainer fork PR and required check behaviour.
- [ ] Review release credentials and tag permissions. A separate tag ruleset should restrict creation/update/deletion of release tags to the intended maintainer/release mechanism. Consider splitting tag verification and publishing into least-privilege jobs; untrusted code must not execute with publish privileges. Keep npm publishing separate until explicitly authorised.
- [ ] Establish a merge rule for the maintainer: read every external PR, inspect dependency, CI and executable-code changes, require green checks and resolve review findings. When a trusted second maintainer is available, require one independent approval and enable CODEOWNERS review if workable.
- [ ] Verify that private conduct and security contact routes work; don't ask people to disclose vulnerabilities or private source in public issues.
- [ ] Ensure starter issues have narrow boundaries, testable acceptance criteria and appropriate labels.

## Show HN

Post the working repository, not a signup or marketing-only page: https://github.com/sirnax/block-beaver

See [Show HN guidelines](https://news.ycombinator.com/showhn.html). Make the working package easy to try and be available to discuss it; don't solicit votes or coordinated comments.

## After posting

- Triage user reports and answer technical questions; request public minimal reproductions instead of private source.
- Track genuine first-time installations, useful issues, accepted contributions, and stars/forks as secondary discovery signals.
- Convert recurring requests into roadmap issues. Avoid committing to features or additional languages before evaluating the evidence.
