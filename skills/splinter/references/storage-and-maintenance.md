# Storage compaction, paged reads, and metadata maintenance

Use this reference before running `workspace compact`, paging collections with `workspace read`, or running/recovering `workspace maintain`.

## Compaction vs. metadata maintenance

Read the current `workspace.compact` schema before selecting compaction options. The new product path uses segmented overlay v3; old append/bounded/latest format and performance documents remain evidence for their matching binaries or explicit development fixtures. Never change mode/version/home/key to bypass pending work. Metadata collection uses `workspace maintain`, not journal compaction. Both preserve independent results, native identity and reader protection.

## Paged collection reads (`workspace read`)

Read `schema workspace.read` before paging results/applies/files/applied-paths/plans/selection/conflicts. Retain the exact root/cursor; previews are not the complete write set. A same-intent/digest apply retry may omit paths to recover its fixed selection; omitted paths on a new intent mean full scope. Git captures retain file/range results and a protected immutable basis; explicit branch integration materializes Git results only when needed.

Also inspect `workspace.read` collections `selection`, `maintenance-residuals`, `deferred-reclamation` and `preserved-scratch`. Selection binds `--plan-id`. Deferred scopes are `content|ranges|content-references|journal-packing|journal-indices|read-only-replay`; `content-references` is a store scope, not a collection. Original publication scratch uses `preserved-scratch` with `--store-scope workspace-original`. Journal pages bind preserved artifact ownership to the exact overlay identity; actual lifecycle qualification remains pending. A returned `journal-indices` request key selects its preserved native inventory for paging. Preserve referenced/deferred data and the exact owner/scope/root-bound cursor; these pages never authorize force deletion.

## Metadata maintenance and residual recovery (`workspace maintain`)

Read `schema workspace.maintain`; use `workspace maintain --id <id> --request-key <key> --scope workspace|shared|content|ranges|all --home <home>`. Keep the exact key/scope from `nextActions` after space/I/O failure. Pending maintenance blocks a different request/new mutation; normal Editor stop is allowed. Completed requests return receipts only. Status observes summaries without collection. Protected unknown residue is retained and queried with `workspace read --collection maintenance-residuals --request-key <key> --store-scope <store>` and a root-bound cursor. Never delete unknowns or change identities to bypass recovery. Native all-target handle costs can grow separately from the metadata cache. See [current storage](../../../docs/scalable-storage.md) and qualification; do not claim constant disk/time or general RAM/speed gains.
