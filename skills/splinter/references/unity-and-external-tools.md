# Parallel Unity Editors, development views, and optional external tools

Read this reference before launching owned Unity Editors, overlapping parallel Unity workspaces, running development views, or combining Splinter with MCP or Unity CLI.

## Overlapping preparation and shared preferences

For independent Git tasks, the agent can overlap two `workspace ensure` calls with different stable keys and the same fixed project/home/base/Library basis. Prepare that Library once before dispatch and use one writer per returned task path. Check each response independently. Advance an individual task when its own admission and dependencies are confirmed. On a failed or lost response, preserve that task and inspect its supplied next action before resuming the same identity. A timeout alone never authorizes a duplicate write. Keep each peer's release tied to its own authorization. The bounded parallel preparation verification covers small Editor-free A/B.

With independent Editors sharing user preferences, coordinate their settings transitions as described in [external validation](../../../docs/alpha-workspaces.md#shared-preferences-and-external-validation). Storage preparation and steady Play can still overlap. Confirm Play exit from its request-correlated Edit-mode event and settled state, not a required domain-ID change. Preserve uncertain execution and inspect the same request rather than extending limits or repeating mutations.

## Pre-fan-out compilation, delivery, and ordered shutdown

Before creating parallel Unity workspaces, verify that the common input compiles with the project's installed Editor. Use the current original's completed compilation for the same saved source, packages and Editor, or compile a verified native test fixture in batch mode. For a benchmark, retain the input identity, fresh Editor log and successful exit receipt. Reuse that proof for peers on the same input. A compiler or Bee postprocessing failure, a package read error, or a Safe Mode dialog stops fan-out until the failed input or mount is diagnosed.

Probe package access at each returned path before launch. Deliver a finished source edit to its own admitted workspace while startup proceeds when the files are safe to edit externally. Verify the exact compiled change when the Editor reaches readiness. A first refresh that already compiled the delivered code satisfies that compilation step. If compilation is still needed, submit the module's edits together and request one refresh. Keep loaded-code and behavior checks for each module.

On a ready module, save the scenes and assets, checkpoint the live task and review its fixed original publication. Serialize only the reviews and writes that share the original. Start authorized final preservation and reclamation for that task after its consumers are done. Inspect native licensing-client ownership before stopping an Editor that may supply a peer. Other work can continue through normal shutdown. Confirm a zero root exit code and an empty process group before advancing a dependent shutdown. If a stop times out or returns `EditorExitedAbnormally`, inspect the task's status, log and saved files before resuming its final request. Await every release receipt before restoring the Library. See [process exit receipts and recovery](../../../docs/storage-and-resources.md#processes-and-memory).

Compare identical one-script edits on equally warm native and mounted projects when attributing import costs. See [Unity timing diagnostics](../../../docs/development-cli.md#unity-readiness-and-shutdown-timing).

## Owned Unity Editor lifecycle and development views

Read the `unity.start` and `unity.stop` schemas and [Unity workspaces](../../../docs/alpha-workspaces.md). Pass the same workspace ID/home; target only its returned project and owned Editor. Observe actual readiness after pending responses. Readiness describes the owned Editor process; it does not certify compile or test success. For refresh, compilation, Play, tests, builds and capture, use the Editor UI or optional installed tools chosen by the agent.

Optional source view/cache is a [development CLI](../../../docs/development-cli.md) storage path. This development path accepts only a Git worker without a Library graft; ordinary task Library sharing uses `--library-basis`. Use `scripts/splinter-dev.ps1 schema view.execute` and `view --input <request.json> --home <home>`. Follow [view lifetimes](../../../docs/view-workflow.md) and its owner/request identities. Do not hot-switch an Editor or treat a candidate as proof that the current worker is correct. Do not stop the original or a peer Editor to obtain access.

## Optional MCP and Unity CLI boundary

MCP and Unity CLI are optional external tools chosen by the agent from the user's installed tools. Splinter's workspace/storage, immutable bases, Library and unchanged-file references, range changes, independent results, safe original application and owned-resource lifetimes work without either tool. No external tool name, version or private API is a product prerequisite or gate. Installing, downgrading, patching or producing/running modified external packages is outside Splinter's scope.

Read the chosen tool's current help/schema and match its actual absolute project path and PID/start identity to the returned workspace and owned Editor before mutation. Use explicit per-call targets where available. Discovery omissions do not prove an Editor is absent; reload can change sessions/ports. Preserve request/job identities and detailed results, inspect uncertain execution, and never automatically repeat writes or tests on timeout.

Use the returned project path as the external CLI working directory as well as its explicit per-call target. Recheck the exact target after domain reloads or changes to external connections.

Splinter does not issue compile requests or maintain a compile-success claim. Use `workspace checkpoint` to preserve stable source, including editorless or failed-compilation work. Independent-result, journal-seal, owned-resource and target/dirty guards remain authoritative. Refresh, compilation, scene/asset editing, Play, tests, builds, capture and result judgment belong to the agent and whichever external tool or Editor UI it chooses.

## Check remaining MCP connections after an Editor stops

Only when an external tool is in use, check known remaining original/peer connections and their project/PID/start identities before further external requests after an Editor stops. Preserve healthy servers and unrelated Editors. An external package shutting down its own shared server is that tool's and the agent's responsibility; Splinter does not manipulate its callbacks, run-state files or server lifecycle. Follow the tool's existing authorized recovery procedure, preserve uncertain requests and report unresolved connections separately from Splinter reclamation. Do not automatically change packages/global settings or generate modified tools for recovery. If no external work remains, no server restart is needed. See [the optional tool boundary](../../../docs/unity-mcp-response-recovery.md#checking-remaining-mcp-connections-after-editor-shutdown).
