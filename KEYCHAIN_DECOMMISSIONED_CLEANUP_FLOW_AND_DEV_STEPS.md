# KeyChain (SailPoint IIQ) Decommissioned Application Cleanup

## Canonical Unified Flow (Merged from all shared diagram parts)

This is the single de-duplicated flow for **KeyChain (IIQ 8.4 P2)** cleanup automation using **Asset ID** as the master correlation key.

1. Start scheduled or manual execution.
2. Read retired assets from SQL Server table `dbo.spt_tpi_applications` where `status = 'Retired'`.
3. For each `assetId`, check idempotency tracker (`CustomObject: RetiredAssetTracker.processedAssetIds`).
   - If already processed, skip.
4. Validate whether this retired asset is in KeyChain scope (application/objects present with matching `extendedAttributes.assetId`).
   - If not found in KeyChain, mark as "no in-scope objects" and continue to next asset.
5. Locate the application linked to `assetId`.
   - If found and app type is `delimited`, execute file/folder cleanup rule.
   - Remove/decommission application object as per approved cleanup action.
6. Check if other linked objects exist for same `assetId`:
   - Entitlements (`ManagedAttribute`)
   - Roles (`Bundle`)
   - NHIDs (`Identity` where `type = 'Non_Individual'`)
7. If no linked objects remain:
   - Update tracker and status (asset handled/decommissioned in KeyChain).
   - Continue to next asset.
8. If linked objects exist, process in parallel-capable branches (do not block one branch on another):

   **Entitlement branch**
   - Create WorkItem for entitlement owner.
   - Approve:
     - Open/trigger application-team action for entitlement deletion at app end where needed.
     - Delete entitlement in KeyChain.
   - Reject:
     - Reassociate entitlement to non-retired Asset ID in same KeyChain application.

   **Role branch**
   - Create WorkItem for role owner.
   - Approve:
     - Delete associated role.
   - Reject:
     - Reassociate role to non-retired Asset ID.

   **NHID branch**
   - Create WorkItem for NHID manager/owner.
   - Approve:
     - Disable/Delete associated NHID.
   - Reject:
     - Reassociate NHID to non-retired Asset ID.

9. SOD policy handling (for affected roles/entitlements only; reassociated items ignored):
   - Identify SOD policies referencing objects touched by approved deletions.
   - If all sides of policy are removed, delete SOD policy.
   - If partially removed, modify SOD policy to keep valid references.
10. Persist completion state:
   - Add `assetId` to `RetiredAssetTracker.processedAssetIds`.
   - Record audit/result summary for the run.
11. End.

---

## Development Steps (Implementation Plan)

## Phase 1: Foundation and Data Retrieval
1. Create/confirm rule shell (Beanshell `type="Rule"`) for debug execution.
2. Implement `getRetiredAssetIds()`:
   - Use `context.getJdbcConnection()`.
   - Execute `SELECT asset_id FROM dbo.spt_tpi_applications WHERE status='Retired'`.
   - Normalize and de-duplicate IDs.
3. Implement tracker utility:
   - `loadProcessedAssetIdsFromCustomObject()`
   - `markAssetIdProcessed()`
   - `isAlreadyProcessed(assetId)`

## Phase 2: Asset-Oriented Orchestration
4. Implement `processAssetId(assetId)` orchestrator.
5. Implement `findApplication(assetId)` via `Filter.eq("extendedAttributes.assetId", assetId)`.
6. Add file-based check (`application.getType().equalsIgnoreCase("delimited")`) and invoke folder cleanup rule stub.

## Phase 3: Object Discovery and Branch Processing
7. Implement `processEntitlements(assetId)` query + candidate list builder.
8. Implement `processRoles(assetId)` query + candidate list builder.
9. Implement `processNHIDs(assetId)` with filters:
   - `Filter.eq("type", "Non_Individual")`
   - `Filter.eq("extendedAttributes.assetId", assetId)`
10. Add branch executor pattern (sequential initially, concurrency-ready abstraction for later).

## Phase 4: Approval Workflow Integration
11. Implement WorkItem creation services:
   - `createEntitlementOwnerWorkItems()`
   - `createRoleOwnerWorkItems()`
   - `createNHIDManagerWorkItems()`
12. Implement approval decision handlers:
   - Approve -> delete/disable path.
   - Reject -> reassociation path.
13. Add timeout/escalation policy and reminder notifications.

## Phase 5: Deletion, Reassociation, and SOD
14. Implement delete handlers:
   - `deleteEntitlement()`
   - `deleteRole()`
   - `disableOrDeleteNHID()`
15. Implement reassociation handlers to move object to non-retired Asset ID with validation.
16. Implement SOD impact analyzer:
   - Load impacted policies.
   - If both sides removed -> delete policy.
   - Else -> modify policy references.

## Phase 6: Reliability, Idempotency, and Ops
17. Enforce transaction boundaries and safe commit checkpoints per `assetId`.
18. Add robust logging/audit object model:
   - Start/end timestamps, object counts, decisions, failures, rollback actions.
19. Add retry strategy for transient DB/context failures.
20. Persist completion to `RetiredAssetTracker` only after successful post-processing.

## Phase 7: Runbook and Scheduling
21. Package execution as TaskDefinition-compatible rule entry point.
22. Add runtime arguments (dry-run flag, max assets per run, specific asset override).
23. Create operations runbook:
   - Preconditions, backout, monitoring, and incident handling.
24. Promote from Debug -> lower environment schedule -> production schedule.

---

## Suggested Method Map (Final)

- `List<String> getRetiredAssetIds()`
- `Set<String> loadProcessedAssetIdsFromCustomObject()`
- `boolean isAlreadyProcessed(String assetId, Set<String> processed)`
- `void processAssetId(String assetId)`
- `Application findApplication(String assetId)`
- `void cleanupFileBasedApplication(Application app)`
- `List<ManagedAttribute> processEntitlements(String assetId)`
- `List<Bundle> processRoles(String assetId)`
- `List<Identity> processNHIDs(String assetId)`
- `void createAndRouteWorkItems(...)`
- `void handleApprovalDecision(...)`
- `void processSODImpacts(String assetId, ImpactSummary impact)`
- `void markAssetIdProcessed(String assetId)`

## Execution Note
Use **dry-run mode** during initial rollout to validate object discovery, owner resolution, and SOD impact calculations before enabling destructive operations.
