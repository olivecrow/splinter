---
name: splinter
description: Use Splinter to create or resume an isolated Windows/NTFS workspace when the user requests parallel work or another task makes independent work necessary, and to preserve, integrate, or explicitly discard that task. Don't use when direct work in the current path is safe and isolation is unnecessary. Use the existing CLI and the task's saved identity rather than a runner or automatic conversation binding.
---

# Splinter workspace use

Read [the current validation limits](../../docs/verification/README.md) before scheduling large work. The retained 100k fixtures/providers are stopped; do not automatically resume 17GiB/full lifecycles/ABBA/the whole gate. Their obligations remain unqualified. Preserve exact state and distinguish the passed small Unity/focused tests from unproved large-project usability and small-input performance preservation. This instruction does not authorize release/discard of retained fixtures.

## Distribution, CLI location, and reference guides

This skill ships in the Splinter repository and can be read directly from a source checkout or installed as an Antigravity plugin (`agy plugin install https://github.com/olivecrow/splinter`). Automatic conversation binding and Codex auto-discovery are not implemented, and Splinter ships no custom installer.

- **Resolve `<product-root>/scripts/splinter.ps1`** from project instructions, user configuration, or the conversation (pointing to an existing built local Splinter source checkout).
- **Do not build inside an installed plugin staging directory** (such as `~/.gemini/config/plugins/splinter`), which is treated as read-only and replaced on plugin updates, and do not assume prebuilt binaries are bundled there. If no built checkout exists yet, clone and build Splinter in a separate local directory per [the start guide](../../docs/agent-start.md) and [README](../../README.md), preserving active task homes and their matching executables.
- **Owning documents** remain under `../../docs/` relative to this skill directory (staged alongside `skills/` in plugin installs as well).

Read the matching focused reference before running specialized operations:

| When you need to... | Read |
| --- | --- |
| Select Git, Plastic, or plain-folder mode, prepare/restore a shared Library, or check Windows Unity path/preferences/storage contracts | [references/source-modes.md](references/source-modes.md) |
| Run `workspace compact`, page large `workspace read` collections, or run/recover `workspace maintain` | [references/storage-and-maintenance.md](references/storage-and-maintenance.md) |
| Launch/stop owned Unity Editors, overlap parallel Unity tasks, use dev views, or coordinate optional MCP/Unity CLI connections | [references/unity-and-external-tools.md](references/unity-and-external-tools.md) |
| Capture checkpoints, publish to the original (stopped or live), run `checkpoint --release` or `workspace discard`, or recover from errors/`reclaim-pending` | [references/termination-and-recovery.md](references/termination-and-recovery.md) |

## Ownership boundaries

Splinter owns workspace/storage and owned Editor lifetimes, durable independent results, and safe explicit integration/reclamation/discard. The agent uses existing file/Git tools, MCP, or Unity CLI for project work and judgment. Setup and handoff records, tool/mode selection, conflict resolution, generated-source merging, and game validation are agent procedures. Do not request a Splinter installer/binding framework, queue/automatic mode selector, or duplicate Unity authoring/test API to perform those tasks. The [scope plan](../../docs/plans/implementation-plan.md#agent-procedures-and-exclusions) owns the boundary; current schemas and safety gates remain authoritative.

The product goal is for Splinter itself to provide parallel workspaces whether an external VCS is present or absent. VCS adapters protect Splinter's isolation, original/peer ownership, storage and memory efficiency from shared administration, registrations, locks, and VCS caches. Assess compatibility by actual Splinter workspace behavior and resource costs. Current modes are Git, plain-folder, and Plastic compatibility. Read the [Plastic contract](../../docs/plastic-project-basis.md) and its current qualification before use; fake lifecycle evidence is not native support.

## Decide whether to use a workspace

| Evidence | Action |
| --- | --- |
| A saved workspace is already attached to this task | Resume that identity, even if the original Editor becomes available. |
| The user explicitly requests parallel/isolated work | Create a workspace within the registered project/home policy. |
| Another task owns the required project/Editor and this task needs independent work | Use Splinter if the existing project policy permits it; preserve the other task. |
| Independent work is unnecessary and the current path is suitable | Work directly. Create no Splinter snapshot/workspace/Editor and no Codex worktree. |
| Occupancy or ownership cannot be established | Keep it unknown. Check whether a supported isolated path exists; do not infer idle or take over an Editor. |

An open Editor alone does not prove another writer is active. `doctor` and workspace lists do not establish global Editor idleness. Do not create a workspace for every request, nest a Codex worktree inside Splinter, or change an existing task's baseline to follow the latest original HEAD.

## Discover the current contract

Use an absolute CLI path, an existing Release build, and ordinary Windows privileges:

```powershell
pwsh -File <product-root>/scripts/splinter.ps1 capabilities
pwsh -File <product-root>/scripts/splinter.ps1 schema workspace.ensure
```

`capabilities` and `schema <command>` are the authority for available commands, inputs, effects, and retry policy. Read a command's schema before its first use. `doctor --project <source>` diagnoses prerequisites but is not an execution/ownership/Editor-ready certificate. A missing build or WinFsp installation needs its stated setup action; ordinary workspace commands do not elevate or install a helper automatically. Never elevate the entire CLI, Git, or Unity to bypass that result.

Select the matching source and storage path after reading [references/source-modes.md](references/source-modes.md):

- **Git:** `--source git --storage git-snapshot` (clean commit; optional `--library-basis <id>` after explicit `library prepare`).
- **Plastic SCM / Unity Version Control:** `--source plastic --storage plastic-snapshot --base <changeset@repository@server>` (ordinary-user `cm` read access; optional `--library-basis <id>`).
- **Plain folder (no VCS):** `--source none --storage project-snapshot --project-basis <id>` after explicit `project prepare --application none|unity`.

Use the absolute source and home, the selected supported input and basis, and a stable key for this task. Keep application/source/basis and project/key/id/home/digest fixed across handoffs. Do not invent a new home to bypass an existing registration or ownership failure, and do not initialize VCS, remove VCS directories, check in source, or change storage mode to bypass errors. Unsupported state is preserved and rejected.

## Create, use, and resume the same task

```powershell
pwsh -File <product-root>/scripts/splinter.ps1 workspace ensure --project <source> --key <task-key> --base <base-ref> --storage git-snapshot --home <home>
```

Read the JSON response, including `status`, `terminal`, `error`, `retryDisposition`, and `nextActions`. Exit code alone is insufficient. `Accepted` is pending; poll the supplied next action. A failure is not a usable workspace or completed cleanup.

When `ensure` succeeds, retain these values from the request/response in the task's conversation or handoff:

- Absolute product CLI, source project, home, stable key, base ref, and any explicitly supplied storage/budget options.
- Workspace ID, `data.workspace.path`, `data.controlPath`, request digest, base revision, and snapshot identity when reported.
- Any pending operation's exact input and next action. For discard, retain the intent key and expected request digest.

Use **the returned `data.workspace.path`** as the working directory and absolute file-tool target for editing, Git, and project tools. Do not substitute the source path or assume `cd` changes other tools' roots. The returned path does not grant a tool sandbox permission: report a real access failure and preserve the task rather than falling back to edits in the original.

For a later CLI invocation or continued conversation, use the saved absolute CLI/home and the **same ensure request**. Confirm the returned ID, root, request digest, base revision, and snapshot still match before writing. Do not select a global "last workspace", create a fresh key to escape an error, or silently return to the original.

Use one writer for a task path. Short CLI locks and provider process identity do not constitute an exclusive conversation lock for arbitrary file edits. If the handoff is ambiguous or another writer may still be active, establish which task may write before editing; automatic session binding and stale-writer exclusion are not provided by this skill.

`workspace status --id <id> --home <home>` observes that task. When current source verification is needed, use `--verify-source`; reserve `--audit-source` for a full audit or damaged verification cache. Do not turn every status poll into a full source scan. For `workspace compact`, paged `workspace read` collections, and `workspace maintain` recovery, read [references/storage-and-maintenance.md](references/storage-and-maintenance.md).

## Schedule independent work and finish ready workspaces

- Start authorized workspace preparation at kickoff once the task and basis are fixed. If the task needs Unity, request its owned Editor as early as its workspace and launch dependencies allow, ideally before drafting the implementation. Observe actual Editor readiness before using it, and keep the required ordering for Editors that share preferences or helpers.
- While workspace preparation, Editor startup, compilation, publication, normal shutdown, or reclamation is pending, advance useful work that does not depend on that operation. Draft code outside the pending workspace, review another fixed result, prepare integration or verification, or work in an independent workspace. Check the pending command's exact status between those steps. Keep writes out of paths subject to the pending operation's ownership or consistency checks.
- Finish each workspace as soon as its result, required checks, dependencies, and explicit authorization allow it. Preserve the fixed result, apply it promptly when requested and safe, and reclaim the workspace once it has no remaining work and release is authorized. Process ready workspaces without an all-task barrier. Keep dependent results and writes to the same original in their required order, and confirm each workspace's own final receipt.

When workspace B needs a dependency from A, checkpoint A and read `schema workspace.import`. Plan and apply to B's ID with `--from <A> --result <A-result>`, repeating `--path` for selected dependencies. Keep the receipt and retry identity with B, and use B's live Editor permit when it is running. See [workspace import](../../docs/workspace-import.md).

Before launching owned Unity Editors (`unity start` / `unity stop`), overlapping parallel Unity tasks, or using optional MCP/Unity CLI tools, read [references/unity-and-external-tools.md](references/unity-and-external-tools.md). Splinter does not issue compile requests or certify compile/test success; match the external tool's actual project path and PID/start identity to the returned workspace, and inspect remaining MCP connections after an Editor stops.

## Match termination to the user's intent

Read [references/termination-and-recovery.md](references/termination-and-recovery.md) before executing checkpoints, original publication, release, or discard. Every checkpoint requires an explicit stable `--request-key` (retain `data.resultGeneration.id`).

| Intent | Operation |
| --- | --- |
| Continue later / keep the current work | Retain the same workspace and identity; stop its Editor only when needed. Conversation/Editor end is not release or discard. |
| Preserve a result without applying it | Use the applicable independent-result path. For a range-journal workspace, use `workspace checkpoint --release` when cleanup is also requested; otherwise retain the checkpoint and release only when requested. |
| Apply the result | Use external validation as needed, checkpoint, and explicit integration (`--target original --result <id>` with reviewed plan/intent/digest and stopped reservation or exact live-original cooperation permit), checking current original/dirty/conflict guards; then release when requested. A commit request alone does not authorize integration or remote push. |
| Throw away this workspace's work | Use explicit `workspace discard` with the exact ID, intent key, expected digest, and home. A successful validation/checkpoint is not required. |

```powershell
# Preserve final result and reclaim when no integration is needed between them
pwsh -File <product-root>/scripts/splinter.ps1 workspace checkpoint --id <id> --request-key <capture-key> --message <description> --release --home <home>

# Explicit discard
pwsh -File <product-root>/scripts/splinter.ps1 schema workspace.discard
pwsh -File <product-root>/scripts/splinter.ps1 workspace discard --id <id> --intent-key <stable-discard-intent> --expected-request-digest <saved-digest> --home <home>
```

## Handle a failed or incomplete operation

Use structured error codes, retry policy, and the exact supplied next action. Retain evidence and the failed task, and read [references/termination-and-recovery.md](references/termination-and-recovery.md) for full recovery rules. Correct request errors explicitly; retry only when the reported condition permits it, keeping the same identity/intent. Do not add compatibility fallbacks, delete control files, change permissions, or start a new task to conceal an error.

`reclaim-pending` means results are preserved but physical snapshot reclamation is still blocked. Only an explicit retry of the same task/home may reclaim. Shared/unknown resources are not zero. Never sweep another workspace's snapshots or report `release`/`discard` as complete while the operation is failed or waiting.

Report the chosen direct/isolated path, retained task identity, actual operation outcome, and any pending action. Qualify the evidence you observed; do not promote fixture-only or unrun Editor/installation scenarios to general support.
