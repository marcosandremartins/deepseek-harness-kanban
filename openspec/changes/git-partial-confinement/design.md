# Design

## Context

See `proposal.md` for motivation. The native executor in `src/host/native.ts` resolves every participating conversation's sandbox policy, selects the narrowest common policy, wraps the Git argv through the host sandbox provider, and spawns the wrapped argv. A task without conversations has no policy to inherit; its Git reads were rooted at the Git root under the default mode and its worktree writes ran with full access.

## Decisions

### Accept partial enforcement for plugin-built Git only

The gaps a partial backend leaves, unconfined reads and hard-link aliasing, matter when the confined process runs untrusted code that could exploit them. Kanban Git commands are fixed argv the plugin builds from validated, canonical inputs, so the write fence a partial backend does enforce is the guarantee these commands need. Scripted stages run user code and keep requiring full enforcement through `src/host/scripted/native-policy.ts`.

Alternative rejected: keep failing closed with a better message. Worktrees would stay unusable on Windows unless the user ran with full access, which removes every fence instead of the two gaps.

Alternative rejected: run Git unconfined whenever the backend is partial. It drops the write fence that the partial backend still enforces.

### Worktree mutations run unconfined as user actions

`git worktree add`, `remove`, and `repair` touch a destination that is normally a sibling of the repository or under the configured worktree base path, outside every conversation's workspace. On Windows the process sandbox grants writes to the workspace root only, so a confined mutation cannot succeed there even when a path preflight admits it. These mutations are explicit user actions with plugin-built argv, and the plugin already ran them unconfined for tasks without conversations. They now run unconfined for every task, and their preflight canonicalizes paths without checking writable roots.

Moving the task's conversations into a created or attached checkout belongs to the same action, so its preflight uses the same rule. Holding it to writable roots would refuse the move after Git already created the checkout and leave it unadopted. The move still grants nothing: the host keeps a conversation's sandbox root at its original directory, and a later write it denies is surfaced as before.

Alternative rejected: stay confined and fail early with guidance. The configured worktree base path, the default destination, would stay unusable for confined conversations on Windows.

Alternative rejected: run unconfined only when the target is outside the enforceable roots. It needs a per-platform model of what the host process sandbox actually grants, which the public sandbox API does not expose.

### A three-valued access instead of a boolean

`GitAccess = 'read' | 'write' | 'worktree'` names which rule applies. A read is confined and skips the writable-root preflight; a write is confined and checked against every participant's writable roots; a worktree mutation is unconfined and only canonicalized. A boolean could not tell an ordinary write from a worktree mutation.

## Risks / Trade-offs

- A worktree mutation from a read-only or confined conversation can write outside that conversation's sandbox. This is accepted because the mutation is a user action on a plugin-validated target, matching the prior behavior for tasks without conversations.
- Under a partial backend, other plugin Git commands can read anywhere and follow hard links outside the workspace. Their writes stay fenced to the policy's workspace.
