# Contributing to ExtraTunnel

Thanks for helping. This is the default guide for every ExtraTunnel repository; a repository's own CONTRIBUTING.md, when it has one, goes further and takes precedence (build commands, tests, the files to change for a fork).

| Repository | What it is |
| --- | --- |
| [shield-android](https://github.com/extratunnel/shield-android) | The Android app |
| [desktop](https://github.com/extratunnel/desktop) | The Mac and Windows app, with the on-device sealing engine and gateway |
| [browser-extension](https://github.com/extratunnel/browser-extension) | Seals ChatGPT, Claude and Gemini in the browser |
| [cloud](https://github.com/extratunnel/cloud) | ExtraTunnel Cloud: the API and console on Cloudflare Workers, self-hostable |
| [bench](https://github.com/extratunnel/bench) | The detection benchmark and its held-out data |

## Before you start

- **Security problems** go to a private report, not an issue: see [SECURITY.md](SECURITY.md).
- **Questions and ideas** go to the repository's Discussions. A bug report or a feature request goes in its Issues, using the forms.
- **For a large change**, open an issue or a discussion first, so we can agree on the approach before you spend time on it.

## Pull requests

1. Fork the repository and branch from `main`.
2. Keep one change per pull request, with tests. Follow the repository's `AGENTS.md`: it lists the commands, the layout and the conventions, for people and AI coding agents alike.
3. Use synthetic data only: fictional people ("Alex"), `example.com` addresses, reserved test numbers. No real personal data, customer data or credentials, anywhere, including screenshots.
4. New source files start with the two SPDX lines used in the files around them.
5. Fill in the pull request template. CI and the CLA check must pass, and a maintainer reviews every change.

Each public repository is exported from ExtraTunnel's main development repository, which is the source of truth. When your pull request is approved, a maintainer applies your commits there with your authorship kept (`git format-patch` and `git am`), and they come back to the public repository with the next sync. Your pull request is then closed with a link to the sync commit.

## Contributor Licence Agreement

Before your first pull request is merged, you sign the repository's [Contributor Licence Agreement](https://github.com/extratunnel/desktop/blob/main/CLA.md) by replying to the CLA bot's comment. You keep the copyright in your contribution; ExtraTunnel may offer it under the AGPL-3.0 and under its commercial licence. You sign once, and it covers your later contributions.

## Wording

ExtraTunnel is a security product, so wording is part of correctness. In UI text, docs and commit messages, don't write "never", "guarantee", "100%" or similar absolutes; say what was tested. Say **readiness**, not compliance.

## Code of conduct

Everyone who takes part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
