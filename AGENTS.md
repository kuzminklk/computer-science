# AGENTS.md — working rules for this repository

Scope: umbrella repository `kuzminklk/computer-science`. Read [README.md](README.md) first.

## Repository layout

- Every top-level folder is an independent Git repository included here as a submodule (see `.gitmodules`; `branch = main`).
- Child repositories manage their own nested projects as submodules (for example `artificial-intelligence/web/*`, `harvard/fundamentals/web/*`, `own/web/*`).

## Submodule workflow

- **Register every standalone nested repository as a submodule** of its immediate parent repository using SSH (`git@github.com:kuzminklk/<repo>.git`) and `-b main`. Never leave untracked nested `.git` directories.
- **Keep folder names aligned with GitHub repository names.** When renaming a submodule folder or repository:
  1. Confirm clean working trees, rename the GitHub repo, and update `origin`.
  2. Move the submodule via `git mv <old-path> <new-path>`, update `.gitmodules` (`path` and `url`), run `git submodule sync`, and update the child repo's `AGENTS.md` and `README.md`.
  3. Commit and push child → parent repository → `computer-science`.
  4. Re-open the project at the new path in Antigravity (`ConversationService` cannot change an existing project's directory path).
- **Propagate submodule updates bottom-up:** push child commits to `origin/main` first so every gitlink resolves on GitHub, then commit and push each parent pointer update up to `computer-science`.
- **Keep the `README.md` table current** when adding, removing, or renaming top-level submodules.
- **Leave unrelated dirty or uninitialized submodules untouched**; do not stage, commit, or revert changes outside the task scope.

## Git and commit conventions

- Write documentation and commit messages in English; keep commits atomic and revertible.
- Never force-push or rewrite published history without explicit approval.
- Every AI-authored commit ends with two Git trailers after a blank line:
  ```text
  Agent: <harness name>
  Model: <model id>
  ```
  Put effort/tier and role qualifiers in parentheses (for example `(High)`, `(Max)`, `(XHigh)`, `(High, Orchestrator)`). `Orchestrator` is reserved for Antigravity plan/execute runs. Do not add trailers on behalf of a human author or duplicate them when amending.
