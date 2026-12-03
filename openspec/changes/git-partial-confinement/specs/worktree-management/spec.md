# Spec Delta

## MODIFIED Requirements

### Requirement: Preserve host policy and report compatibility failures
Worktree operations and conversation directory changes SHALL respect the active host filesystem policy. The plugin SHALL surface actual sandbox denials or unsupported host integration rather than bypass them or claim the denied operation succeeded. Changing a working directory or attaching a worktree SHALL NOT be treated as granting filesystem permissions.

Git commands the plugin builds itself SHALL run through the host confinement backend under the participating conversations' policies and SHALL accept a backend that reports full or partial enforcement. A missing backend, a failing backend, or any other enforcement result SHALL fail closed before Git runs. Scripted stages SHALL keep requiring full enforcement.

Creating, removing, and repairing a worktree with Git SHALL be host-side user actions: they SHALL run without process confinement, SHALL canonicalize every target path, and SHALL keep the repository ownership, target, sharing, and discard checks. Moving a task's conversations into a checkout it created or attached SHALL complete that action: the destination SHALL be canonicalized and SHALL NOT be held to a conversation's writable roots, and the move SHALL NOT grant the conversation any access. Every other Git read and write SHALL stay confined, and a write SHALL be refused when a participating policy does not permit every required path.

#### Scenario: The operating system denies worktree creation
- **WHEN** the operating system refuses a filesystem effect of an unconfined worktree creation, removal, or repair
- **THEN** the plugin reports the Git failure and does not report the operation as successful

#### Scenario: Host policy denies a confined Git write
- **WHEN** a Git write other than a worktree creation, removal, or repair needs a path outside a participating conversation's permitted roots
- **THEN** the plugin reports that denial and does not bypass the policy or report the denied write as successful

#### Scenario: A new directory does not confer access rights
- **WHEN** a conversation targets an attached worktree outside its original workspace grouping and a subsequent required operation is denied by the host policy
- **THEN** the plugin surfaces the actual denial rather than presenting the working-directory change as authorization to access that location

#### Scenario: A partially enforcing backend runs plugin-built Git
- **WHEN** the host confinement backend reports partial enforcement, as the Windows ACL backend does
- **THEN** a plugin-built Git command runs through the backend's wrapped argv instead of failing with `SANDBOX_INCOMPLETE`

#### Scenario: Worktree creation outside every workspace
- **WHEN** a task whose conversations are confined creates a worktree under a base path outside their workspaces
- **THEN** `git worktree add` runs without process confinement after its target is canonicalized and validated
- **AND** the task's conversations move into the new checkout without its path being held to their writable roots
