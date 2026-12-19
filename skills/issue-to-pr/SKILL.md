---
name: issue-to-pr
description: >-
  Reads a GitHub issue, creates a branch, implements and verifies the fix or
  feature, commits the changes, pushes the branch, and opens a linked pull
  request. Use when given a GitHub issue URL, owner/repo#number, or issue
  number and asked to solve it or create a PR for it.
---

Given a GitHub issue, implement the requested change end-to-end and open a pull request linked to it.

Issue: $ARGUMENTS

If no issue reference is provided (URL, `owner/repo#number`, `#number`, or issue number), ask the user for it and stop.

---

## Workflow

### 1. Fetch the issue
- Read the issue title, body, labels, acceptance criteria, and all comments.
- Prefer GitHub MCP tools when available; otherwise use `gh issue view <issue> --comments`.
- Check for existing linked PRs or branches. If an open PR already addresses the issue, stop and ask the user how to proceed.
- If the target repository differs from the current workspace, confirm the local checkout before making edits.

### 2. Prepare the branch
- Check `git status` and the current branch. If there are uncommitted changes unrelated to the issue, stop and ask the user before proceeding (do not stash or discard them automatically).
- Determine the base branch (default branch via `git remote show origin` or repo metadata, unless the issue specifies another base).
- Fetch and update the base branch cleanly (`git fetch origin <base>` and branch off `origin/<base>`).
- Create a new branch named `<type>/<issue-number>-<short-slug>` (e.g., `fix/42-handle-null-token`, `feat/108-csv-export`), where `<type>` matches conventional commits (`feat`, `fix`, `refactor`, `test`, `chore`, `docs`, `perf`).

### 3. Inspect & plan
- Locate the relevant files, conventions, and existing tests.
- Check whether the issue has clear acceptance criteria. If requirements are ambiguous, underspecified, or involve risky/irreversible design choices (schema changes, breaking API changes, auth/permission changes), pause and ask the user before writing code.
- For non-trivial changes, share a brief step-by-step plan before editing.

### 4. Implement
- Make the smallest, cleanest change that satisfies the issue requirements and matches existing repository patterns.
- Avoid unrelated refactors, formatting churn, or edits outside the issue's scope.
- Add or update unit/integration tests covering the happy path and main edge cases.

### 5. Verify
- Run the repository's relevant linters, formatters, typechecks, and tests (e.g., `ruff`, `prettier`, `gofmt`, test runner).
- If a check fails due to your changes, fix it and re-run.
- If checks fail for pre-existing reasons or cannot run in the environment, note the exact command and failure — do not hide it or skip silently.

### 6. Review & commit
- Run `git status` and `git diff` to verify only intended, issue-related changes are present and no secrets, debug code, or stray files were added.
- Stage only the relevant files (avoid blind `git add -A`).
- Commit using a conventional commit message referencing the issue:
  `<type>(<scope>): <description> (#<issue-number>)`
  (Keep the subject line under 72 characters, lowercase, no trailing period; add a body if the *why* isn't obvious.)

### 7. Push & open the PR
- Push the branch with `git push -u origin <branch>` (never `--force`).
- Open the pull request targeting the base branch (prefer GitHub MCP tools; otherwise use `gh pr create`):
  - **Title**: concise conventional-commit style summary
  - **Body**:
    ```markdown
    Closes #<issue-number>

    ## Summary
    - <what changed and why>

    ## Verification
    - `<command>` — <result>

    ## Notes
    - <optional: migrations, risks, follow-ups, or manual testing needed>
    ```
  - Use a cross-repo reference (`Closes <owner>/<repo>#<number>`) when the issue lives in another repository.
  - Open as a **draft PR** if verification could not be completed or any requirement remains partially addressed; otherwise open ready for review.

### 8. Report back
Provide:
- PR URL (and whether it is a draft)
- Branch name and commit summary
- Exact verification commands run and their results
- Any open questions, assumptions, or follow-up items

---

## Guardrails
- Never commit or push directly to the default branch.
- Never run `git push --force`, merge the PR, or close the issue manually.
- Never bypass failing checks with `--no-verify` unless the user explicitly asks.
- Never fabricate test results — only report commands you actually ran.
- Respect the repository's `.github/pull_request_template.md` and `CONTRIBUTING.md` if present.
