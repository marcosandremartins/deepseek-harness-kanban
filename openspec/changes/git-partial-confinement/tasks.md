# Tasks

## 1. Git access and confinement

- [x] 1.1 Replace the boolean write flag on `GitExecutor` and `GitPort.assertPolicy` with `GitAccess` in `src/shared/ports.ts`, and thread it through `src/host/git.ts`, `src/host/git-repository.ts`, the worktree reader and writer, create recovery, checkout removal, and the coordinator. Verify with `pnpm run typecheck`.

- [x] 1.2 In `src/host/native.ts`, accept `full` or `partial` enforcement for plugin-built Git and keep failing closed on any other result, a missing backend, or a failing backend.

- [x] 1.3 In `src/host/native.ts`, run `worktree` access unconfined for every task and skip the writable-root preflight for it while still canonicalizing its paths.

- [x] 1.4 In `src/host/worktrees.ts`, preflight the conversation move into a created or attached checkout with `worktree` access, so a confined conversation adopts it.

## 2. Tests and docs

- [x] 2.1 Update `tests/native/native.test.ts`: partial enforcement runs the wrapped argv, an unknown enforcement fails closed, a worktree mutation from a confined conversation runs unconfined while a plain write is still denied outside its roots, and agentless reads stay confined. Verify with `pnpm vitest run tests/native/native.test.ts tests/worktrees`.

- [x] 2.2 Mark worktree add and remove as `worktree` access in `tests/worktrees/git.test.ts`.

- [x] 2.3 State the confinement rule in `docs/operations/boundaries.md` and verify with `pnpm run check`.
