# Background-agent task for Issue #2 (hypothetical, not run)

## Goal
Add regression tests for 121, 122 and 180-minute requests and for exactly 120 minutes. Only test code may change.

## Allowed
- Files: read the whole repository; edit only `src/availability.test.ts` and `src/explain/explain.test.ts`.
- Commands: `git status`, `git diff`, `npm ci`, `npx vitest run`, `npm run typecheck`, `npm run lint`.
- Runtime: max 15 minutes. Isolated cloud sandbox with a fresh clone, no access to my computer.
- Data: fictional rooms and bookings from `src/sampleData.ts` only.

## Forbidden
- Secrets, tokens, `.env` files, production access, deployment.
- Changing `src/availability.ts`, booking logic, messages or sample data.
- Adding dependencies, editing `package.json` or `package-lock.json`.
- Pushing or merging into `main`; force push; deleting branches.

## Required output
- A new branch `agent/issue-2-tests`.
- A diff limited to the allowed files.
- Full `npx vitest run`, `typecheck` and `lint` logs.
- A pull request that links Issue #2, lists changed files, test results and risks.

## Human approval
- I read the diff and the logs, run `npx vitest run` myself and check that only the allowed files changed.
- The PR needs one approval from another person. No merge before that.
- If any check fails or the diff touches a forbidden file: NO MERGE, comment with the reason.

## Rollback
- Before merge: close the PR and delete the branch.
- After merge: `git revert <merge commit>` in a new PR, then rerun the tests.