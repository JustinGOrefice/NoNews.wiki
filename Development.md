# Development

## One-time setup

```bash
uv tool install pre-commit
pre-commit install                 # runs checks on every commit and push
cd app && npm run typegen          # Expo route types (fresh clones only)
```

The app's pre-commit checks run `npm`, so Node 26 must be on the `PATH` where you commit. With
nvm that's your default after `nvm alias default 26`. A git client that doesn't load your shell
profile may not find it.

## Checks

| What | Backend (`cd backend`) | App (`cd app`) |
| --- | --- | --- |
| Lint and code smells | `uv run ruff check` | `npm run lint` |
| Formatting | `uv run ruff format` | `npm run format` |
| Types | `uv run mypy` | `npm run typecheck` |
| Tests (80% coverage floor) | `uv run pytest` | `npm test` |
| Vulnerable dependencies | `uv run pip-audit` | `npm run audit` |
| Everything | | `npm run check` |

`pre-commit run --all-files` runs every hook across the repo.

## App tests

Jest with React Native Testing Library (`jest-expo`). Tests sit next to the code they test,
as `*.test.ts`, never in `src/app`: Expo Router treats every file there as a screen.

- **Device storage** is an in-memory AsyncStorage mock (`jest.setup.ts`).
- **Modules that keep state** (interests, saved stories, feedback, the digest) load through
  `fresh()` from `app/test/fresh.ts`, so each test starts like a new launch. Mock what a module
  imports with `jest.doMock` inside the loader.
- **Testing Library 14 is async:** `await renderHook(...)`, `await render(...)`, and
  `await act(...)`.
- **Story fixtures:** `article(id, overrides)` from `app/test/article.ts`.
- **`EXPO_OS` is fixed when the code is compiled** ("ios" under Jest), so code that depends on
  the platform through it can't be switched in a test. `Platform.OS` can: use
  `jest.replaceProperty`.

- **Code smells:** ruff (bugbear, pylint rules, complexity of at most 10) and ESLint with
  SonarJS (cognitive complexity, duplication, dead code).
- **Security:** ruff's bandit rules, gitleaks secret scanning (blocks commits containing keys),
  dependency audits, and CodeQL analysis on GitHub.

## CI (GitHub Actions)

Every push and pull request runs:

- [`ci.yml`](https://github.com/JustinGOrefice/NoNews/blob/main/.github/workflows/ci.yml): all the checks above, plus a secret scan of the full history.
  The "Protect main" ruleset requires some of these jobs by name. Renaming a job blocks merges
  until the ruleset is updated too.
- [`codeql.yml`](https://github.com/JustinGOrefice/NoNews/blob/main/.github/workflows/codeql.yml): security analysis for Python and TypeScript,
  also weekly.
- [Dependabot](https://github.com/JustinGOrefice/NoNews/blob/main/.github/dependabot.yml): weekly grouped update PRs. Upgrade Expo SDK packages
  with `npx expo install --fix`, not one at a time.

See [[Contributing]] for how changes get into `main`.
