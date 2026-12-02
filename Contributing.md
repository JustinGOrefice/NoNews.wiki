# Contributing

## Branches and pull requests

`main` is protected by a ruleset:

- All changes go through a pull request. Direct pushes, force-pushes, and deleting `main` are blocked.
- All CI and CodeQL checks must pass, and the branch must be up to date with `main` (use the
  **Update branch** button).
- History stays linear: PRs are **squash** or **rebase** merged. The squash commit uses the PR
  title and description, so write those well.
- Review threads must be resolved before merging.
- Merged branches are deleted automatically. Auto-merge is available.

Name branches `feature/<name>` (or `fix/<name>` for bug fixes).

## Issues

Use the issue forms: **Bug report**, **Feature request**, or **Story problem** for a
misclassified, slanted, or inaccurate story (labelled `editorial`).

Report security vulnerabilities privately. See [`SECURITY.md`](https://github.com/JustinGOrefice/NoNews/blob/main/SECURITY.md).

## Documentation

Docs live in this wiki. The repository keeps only what code or GitHub reads directly:
the [README](https://github.com/JustinGOrefice/NoNews/blob/main/README.md), the [editorial policy](https://github.com/JustinGOrefice/NoNews/blob/main/backend/src/nonews/editorial_policy.md),
`SECURITY.md`, `LICENSE`, `app/AGENTS.md` (instructions for AI coding agents), and the
`.github/` templates. When a change affects setup or behaviour, update the wiki page too.
