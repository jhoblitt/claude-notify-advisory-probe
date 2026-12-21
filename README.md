# claude-notify-advisory-probe

[![workflow-lint](https://github.com/jhoblitt/claude-notify-advisory-probe/actions/workflows/workflow-lint.yml/badge.svg)](https://github.com/jhoblitt/claude-notify-advisory-probe/actions/workflows/workflow-lint.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/jhoblitt/claude-notify-advisory-probe/badge)](https://scorecard.dev/viewer/?uri=github.com/jhoblitt/claude-notify-advisory-probe)

A throwaway fixture for [claude-notify](https://github.com/jhoblitt/claude-notify)'s live
tests of GitHub repository security advisories. It holds no code of its own:
draft advisories are created here, commented on and closed, to learn and to pin
what GitHub's advisory API answers. Nothing in it describes a real vulnerability.

## Install

Nothing to install.

## Usage

There is nothing to run. The draft advisories under this repository's Security
tab are made by claude-notify's probes and live specs, and each says so in its
description.

## Development

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/);
commitlint enforces this on every pull request. Every GitHub Action is pinned
to a commit SHA: run `pinact run` after editing a workflow and `actionlint`
before committing it. Where a `Makefile` is present, `make check` is the local gate,
`make tools` installs the pinned linter, and that pin lives in the `Makefile`.

## License

[Apache-2.0](LICENSE)
