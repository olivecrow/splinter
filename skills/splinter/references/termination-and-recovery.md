# Checkpoints, original publication, discard, and failure recovery

Read this reference before capturing checkpoints, publishing results back to the original project, releasing or discarding a workspace, or recovering from a failed/incomplete operation.

## Capture, `checkpoint --release`, and continuing-task publication

Fresh `checkpoint --release` requests collect once between full pre/post seals after normal stop/infrastructure removal. Keep the request key on recovery: a previously fixed generation remains immutable, while closure may collect a newer generation before reclaiming. A standalone release still collects current source. Git scoped-read validation is internal and needs no extra flag; it retains exact reader/ref/receipt guards and full publication validation. See [capture and closure](../../../docs/repeated-original-apply.md).

Use [continuing-task results](../../../docs/repeated-original-apply.md) and [qualification limits](../../../docs/verification/README.md). Every checkpoint needs an explicit stable `--request-key`; retain `data.resultGeneration.id`. Intermediate captures keep the Editor and task usable. All three source modes publish fixed original files through `--target original --result <id>` with reviewed plan/intent/digest; a live original additionally needs the exact external cooperation permit. Save named dirty scenes AND assets, refuse unnamed scenes/Play/uncertain saves, own and release only this request's import/reload deferrals, inspect new dirty state, then safely refresh/reload and verify loaded values. Do not repeat uncertain writes/counter changes blindly. Preserve unsupported state. Use the [storage guide](../../../docs/scalable-storage.md) for the formats and the validation guide for tested inputs.

## Termination sequences and preservation gates

When preservation and reclamation are both authorized and no integration is needed between them, use `workspace checkpoint --id <id> --request-key <capture-key> --message <description> --release --home <home>` for a range-journal workspace. It normally stops its owned Editor and retains the final result while reclaiming resources. Reuse the same invocation only as documented; earlier checkpoints/retries are freshly verified. A separate `unity stop` immediately beforehand is unnecessary unless a stopped-state observation is needed. For final apply-before-release, externally save, normally stop only this task, checkpoint with a fresh key -> integrate the explicit result -> release. Intermediate checkpoint/publication retains the Editor and returns to editing. See LF-01-05.

Use the same checkpoint/integrate/release path in [Unity workspaces](../../../docs/alpha-workspaces.md) for Editor-backed and editorless workers. Checkpoint creates an independent result without claiming compile success. Do not call ordinary release before satisfying its result-preservation gate. Candidate/source/cache dependencies must be handled explicitly, not cascaded away.

## Explicit discard authorization and receipts

```powershell
pwsh -File <product-root>/scripts/splinter.ps1 schema workspace.discard
pwsh -File <product-root>/scripts/splinter.ps1 workspace discard --id <id> --intent-key <stable-discard-intent> --expected-request-digest <saved-digest> --home <home>
```

An unambiguous existing discard instruction is sufficient authorization; do not ask for it again. An explicit request to clean up the known workspaces/Editors of this task also authorizes their applicable preserve/release/cleanup sequence, including all known A/B targets. Multiple known owned targets do not make that instruction ambiguous. Ask only when intended targets or preserve/discard semantics remain unresolved. A tool refusal does not revoke human authorization: finish preservation and verify a permitted cleanup path; retain ownership/dirty/foreign-resource guards and report a remaining technical or approval-review block accurately. Discard removes only this task's owned payload/resources and leaves a receipt. It does not revert already integrated original changes, erase independent result refs, or run repository GC. Detailed intent/recovery/dependency guards are in [workspace discard](../../../docs/workspace-discard.md).

## Failed, incomplete, and `reclaim-pending` recovery

Use structured error codes, retry policy, and the exact supplied next action. Retain evidence and the failed task. Correct request errors explicitly; retry only when the reported condition permits it, keeping the same identity/intent. Do not add compatibility fallbacks, delete control files, change permissions, or start a new task to conceal an error.

`reclaim-pending` means results are preserved but physical snapshot reclamation is still blocked. Only an explicit retry of the same task/home may reclaim. Shared/unknown resources are not zero. Never sweep another workspace's snapshots or report `release`/`discard` as complete while the operation is failed or waiting.

Report the chosen direct/isolated path, retained task identity, actual operation outcome, and any pending action. Qualify the evidence you observed; do not promote fixture-only or unrun Editor/installation scenarios to general support.
