---
name: powerbi-semantic-model
description: "Manages Power BI semantic models, including tables, columns, measures, relationships, field parameters, DAX, Import, DirectQuery and Direct Lake designs, sources, connections, permissions, refresh, and deployment. Load this skill before acting on a semantic model, unless it is part of publishing a PBIP project, which powerbi-report-cli owns. For visuals use powerbi-report-cli."
---

> **CRITICAL NOTES**
> 1. Workspace (incl. ID) from name: list all workspaces → JMESPath filter.
> 2. Item (incl. ID) from workspace ID + type + name: list all items of type in workspace → JMESPath filter.
> 3. Always apply [Tool selection priority](#tool-selection-priority). MCP available + connected → no default to TMDL edits or `az rest`.

# Power BI Semantic Model Authoring — CLI Skill

## Workflow Selector

| User wants                                         | Workflow                                                                             |
| -------------------------------------------------- | ------------------------------------------------------------------------------------ |
| New model from scratch                             | [Create](#workflow-create-new-semantic-model)                                        |
| Inspect metadata (tables, columns, measures, rels) | [Discover](#workflow-discover-semantic-model-metadata)                               |
| Add/edit objects                                   | [Modify](#workflow-modify-an-existing-model)                                         |
| Write/refactor DAX                                 | [Modify](#workflow-modify-an-existing-model)                                         |
| Create/edit field parameter                        | [Field Parameter](#workflow-author-a-field-parameter)                                |
| DAX perf                                           | [Optimize DAX](#workflow-optimize-dax-performance)                                   |
| Best-practice review                               | [Analyze](#workflow-analyze-best-practices)                                          |
| AI prep (Copilot / Data Agents)                    | [AI Readiness](#workflow-semantic-model-ai-readiness)                                |
| Deploy to Fabric workspace                         | [Deploy](#workflow-deploy-to-fabric)                                                 |
| Refresh                                            | [Refresh](#workflow-refresh-semantic-model)                                          |
| Data sources, parameters, permissions              | [Manage in Fabric](#workflow-manage-semantic-model-in-fabric)                        |
| Bind/unbind Fabric connection                      | [Bind](#connection-binding)                                |
| Export / Get definition as PBIP                    | [Export](#workflow-export-to-pbip)                                                   |

## Table of Contents

Load on demand per step; never all at once.

| Topic                            | Reference                                                                          | Load when                                                                                   |
| -------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Modeling                         | [modeling-guidelines.md](./references/modeling-guidelines.md)                      | Before creating/editing any model                                                           |
| Naming                           | [naming-conventions.md](./references/naming-conventions.md)                        | (Re)naming tables, columns, measures                                                        |
| Direct Lake                      | [direct-lake-guidelines.md](./references/direct-lake-guidelines.md)                | Model on OneLake                                                                            |
| TMDL                             | [tmdl-guidelines.md](./references/tmdl-guidelines.md)                              | Before generating/editing TMDL                                                              |
| PBIP                             | [pbip.md](./references/pbip.md)                                                    | PBIP folders                                                                                |
| DAX                              | [dax-guidelines.md](./references/dax-guidelines.md)                                | Writing/reviewing DAX                                                                       |
| Field Parameters                 | [field-parameters.md](./references/field-parameters.md)                            | Field-parameter table (metric selector, dynamic view)                                       |
| Metadata via DAX INFO            | [metadata-discovery.md](./references/metadata-discovery.md)                        | Discovery via DAX INFO functions ([Discover](#workflow-discover-semantic-model-metadata))   |
| DAX Perf Decision Guide          | [dax-perf-decision-guide.md](./references/dax-perf-decision-guide.md)              | Start of any DAX optimization                                                               |
| DAX Perf Patterns                | [dax-perf-patterns.md](./references/dax-perf-patterns.md)                          | After decision guide picks candidates                                                       |
| AI Readiness                     | [semantic-model-ai-readiness.md](./references/semantic-model-ai-readiness.md)      | Copilot / Data Agents prep                                                                  |
| REST API                         | [semantic-model-rest-api.md](./references/semantic-model-rest-api.md)              | `az rest`: TMDL CRUD, refresh, parameters, permissions, properties                          |
| Connection Binding               | [connection-binding.md](./references/connection-binding.md)                        | Bind/unbind ↔ Fabric connection (gateway, cloud, VNet, automatic, none)                     |
| Finding Workspaces/Items         | [factory-ops § Service Operations](../powerbi-factory-ops/SKILL.md#workflow-service-operations) | Resolve workspace/item IDs                                                                  |
| Fabric Control-Plane API         | [REST API § API Rules](./references/semantic-model-rest-api.md#api-rules)   | `az rest` patterns, LRO, pagination                                                         |
| Authentication                   | [prerequisites.md § 3](../powerbi-factory-ops/references/prerequisites.md#3-authentication)                 | `az login`                                                                                  |
| Token Acquisition | [REST API § Authentication & API Audiences](./references/semantic-model-rest-api.md#authentication--api-audiences) | Wrong audience = 401; read before any auth issue |
| Control-Plane REST | [report-cli § LRO](../powerbi-report-cli/references/management-part-02.md#long-running-operations-lro) | LRO polling; pagination = `continuationToken` |
| Definition Envelope              | [REST API § TMDL File Structure](./references/semantic-model-rest-api.md#tmdl-file-structure)    | TMDL definition payloads                                                                    |
| Examples                         | [Examples](#examples)                                                              | End-to-end walkthroughs |

---

## Tool Selection Priority

Highest first:

1. **Tier 1 — `powerbi-modeling-mcp` registered** → MCP for all authoring (new/edit), any source: Desktop, Fabric workspace, local PBIP. Most reliable; live effect, no TMDL desync.

   **Important:** dynamic tool search available (e.g. `tool_search_tool_regex`) → search MCP server `powerbi-modeling-mcp`.

   **Covers writes AND reads.**
   - Inspect/verify → MCP List / Get.
   - **Anti-pattern:** opening/`view`/`glob`/reading `*.tmdl` while MCP connected; MCP model = truth, disk TMDL stale. Sole exception: user explicitly asks to work w/ TMDL files.

2. **Tier 2 — no MCP + PBIP or Fabric workspace** → edit TMDL directly. Load [tmdl-guidelines.md](./references/tmdl-guidelines.md) + [pbip.md](./references/pbip.md). Fabric → round-trip via `az rest` ([semantic-model-rest-api.md](./references/semantic-model-rest-api.md)): `getDefinition` → edit → `updateDefinition`.

**Fallback — neither (e.g. Desktop, no PBIP, no MCP)** → STOP; cannot author. Tell user: (a) install + register `powerbi-modeling-mcp`, or (b) save PBIX as PBIP; then restart.

> **Workflows below are tool-agnostic** (intent only); tool chosen here. Always highest tier available; never mix tools when higher works. Some workflows OVERRIDE this; check workflow's own tool rules before defaulting to Tier 1.

### Connecting to a Semantic Model

Per [§Tools](#tool-selection-priority):

- **Power BI Desktop**: find running instance → connect to local model.
- **Fabric workspace**: per [Finding Workspaces and Items](../powerbi-factory-ops/SKILL.md#workflow-service-operations) (list + filter by name): workspace ID by name, then `SemanticModel` ID by name → connect live or export TMDL.
- **PBIP project**: connect to `[Name].SemanticModel/definition`; [pbip.md](./references/pbip.md) for layout; load only `[Name].SemanticModel/definition` (TMDL).

### Saving Changes to a Semantic Model

Per location + tier ([§Tools](#tool-selection-priority)):

**Live connection (Tier 1 - MCP against Desktop or Fabric workspace):**

- Applied per op; no save.
- **PBIP (live via MCP)**: serialize to `[Name].SemanticModel/definition` at session end; no PBIP folder → [Export](#workflow-export-to-pbip) first.

**Local TMDL editing (Tier 2 - direct file edits or `az rest` round-trip):**

- **PBIP**: already on disk; no save.
- **Fabric workspace**: re-deploy local TMDL (`updateDefinition`, [semantic-model-rest-api.md](./references/semantic-model-rest-api.md)).

---

## Workflow: Create new Semantic Model

**When:** new model from scratch.

1. **Requirements** - interview user → shared view of purpose, source connection + schemas, key entities/facts. **No source info → STOP, `ask_user`. Never guess/fabricate.**
2. **Storage mode** - OneLake → **Direct Lake**; else **Import**. **DirectQuery** only if user explicitly asks.
3. **Star schema** - facts, dimensions, keys.
   - Fact has date(s) → separate date dimension + relationship. Unless requested otherwise: PowerQuery/M partition, not DAX calculated table.
4. **Guidelines** - **MANDATORY: load [modeling-guidelines.md](./references/modeling-guidelines.md) before building any object** (Tier 1 MCP too); + [direct-lake-guidelines.md](./references/direct-lake-guidelines.md) if Direct Lake. Never build from memory.
5. **Build** - per [§Tools](#tool-selection-priority): **prefer MCP for whole model; else TMDL edit.** Empty database (compatibility level 1702+), then per table [Modify](#workflow-modify-an-existing-model) order (partitions → columns → relationships → measures).
   - **Import / DirectQuery** - M parameters (`Server`, `Database`, ...) used in partition M; correct `dataType` + `sourceColumn`.
   - **Direct Lake** - shared named expression via `AzureStorage.DataLake`; `EntityPartitionSource`, `directLake` mode, mapped to lakehouse columns.

   > **One pass, deploy once.** All tables, columns, relationships, measures before deploy; no partial deploy + redeploy. MCP: keep model in session end to end.
6. **Deploy/save** - Fabric workspace → [Deploy](#workflow-deploy-to-fabric); else [Export](#workflow-export-to-pbip). See [§Saving](#saving-changes-to-a-semantic-model). Deploy via build path.
7. **Validate** - [§Validation](#validation-checklist).

---

## Workflow: Discover Semantic Model Metadata

**When:** inspect tables, columns, measures, relationships, hierarchies, partitions, roles, storage internals. Also inventory step for [Modify](#workflow-modify-an-existing-model), [Analyze Best Practices](#workflow-analyze-best-practices), [AI Readiness](#workflow-semantic-model-ai-readiness).

Method (highest first):

1. **`powerbi-modeling-mcp` TOM (List / Get)** - default when registered + connected **with Write access**. Structured, in sync w/ pending edits → preferred while authoring.

2. **DAX `INFO.VIEW` functions** - `INFO.VIEW.*` rowsets. **MANDATORY: before writing or running ANY `INFO`-function DAX, you MUST load [metadata-discovery.md](./references/metadata-discovery.md) first**. Do NOT compose `INFO` queries from memory. **Prioritize if:**
   - **No Write permission**: MCP List / Get need Write; **Build** access → `INFO.VIEW` via `dax_query_operations`.
   - **`powerbi-modeling-mcp` unavailable**: Tier 2 → `getDefinition` + inspect `.tmdl`.

Start narrow: scope-estimation + `INFO.VIEW.*` first, then filter to task objects ([metadata-discovery.md](./references/metadata-discovery.md)).

---

## Workflow: Modify an Existing Model

**When:** add/edit/remove measures, tables, columns, relationships; DAX; UDF refactor; direct TMDL edit.

1. **Connect & discover** - [§Connecting](#connecting-to-a-semantic-model) + [Discover](#workflow-discover-semantic-model-metadata): tables, relationships, measures, storage mode (sets guidelines).
2. **Guidelines** - [modeling-guidelines.md](./references/modeling-guidelines.md) always; [direct-lake-guidelines.md](./references/direct-lake-guidelines.md) if Direct Lake; [tmdl-guidelines.md](./references/tmdl-guidelines.md) for direct TMDL; [dax-guidelines.md](./references/dax-guidelines.md) for any DAX (incl. UDFs).
3. **Plan** - exact adds/edits/removes; check name conflicts + duplicates.
4. **Execute** in order:
   - **Tables** - partitions → columns → relationships → measures.
   - **Relationships** - key columns exist both sides, matching data types;
   - **Measures** - referenced columns/tables exist;
5. **Save & validate** - [§Saving](#saving-changes-to-a-semantic-model) + [§Validation](#validation-checklist).

---

## Workflow: Author a Field Parameter

**When:** create/edit/reorder/rename/delete field parameter. Model-side calculated table only; report slicer + visual out of scope.

Load + follow [field-parameters.md](./references/field-parameters.md).

1. **Connect & discover** - [§Connecting](#connecting-to-a-semantic-model). Detect existing one (column w/ `ParameterMetadata` `"kind": 2`) before creating duplicate.
2. **Route** in [field-parameters.md](./references/field-parameters.md):
   - **Create** → [Workflow: Create a field parameter](./references/field-parameters.md#workflow-create-a-field-parameter) (`table_operations` `CreateFieldParameter`, Tier 1).
   - **Edit** (add/remove/reorder/relabel) → [Workflow: Edit a field parameter](./references/field-parameters.md#workflow-edit-a-field-parameter) (partition rewrite via `partition_operations`; **no** `UpdateFieldParameter`).
   - **Rename/delete** → [Workflow: Rename or delete a field parameter](./references/field-parameters.md#workflow-rename-or-delete-a-field-parameter).
3. **Save & validate** - [§Saving](#saving-changes-to-a-semantic-model) + [§Validation](#validation-checklist). 3 columns + `ParameterMetadata` `"kind": 2` intact → Desktop recognizes it.

---

## Workflow: Optimize DAX Performance

**When:** slow DAX queries/measures, optimize calcs.

> **Hard requirement:** trace-capable client (MCP preferred)

Load + follow [dax-perf-decision-guide.md](./references/dax-perf-decision-guide.md) first; [dax-perf-patterns.md](./references/dax-perf-patterns.md) only when applying candidates. Framework: effort tiers; trace diagnostics → bottlenecks; pattern catalog to test + validate.

---

## Workflow: Analyze Best Practices

**When:** review/audit model vs best practices.

1. **Connect & inventory** - [§Connecting](#connecting-to-a-semantic-model) + [Discover](#workflow-discover-semantic-model-metadata): all tables, columns, relationships, measures, storage mode.
2. **Guidelines** - [modeling-guidelines.md](./references/modeling-guidelines.md) always; [direct-lake-guidelines.md](./references/direct-lake-guidelines.md) if Direct Lake; [naming-conventions.md](./references/naming-conventions.md) for naming; [dax-guidelines.md](./references/dax-guidelines.md) for DAX.
3. **Evaluate** - star schema, naming, cardinality + cross-filter, explicit measures w/ `formatString`, data types + `sourceColumn`, hidden FKs, calc column vs measure, Direct Lake constraints, etc.
4. **Present findings** by severity (critical/recommended/optional): rule violated + fix. Wait for user approval.
5. **Apply approved fixes** via [Modify](#workflow-modify-an-existing-model).
6. **Save & validate** - [§Saving](#saving-changes-to-a-semantic-model) + [§Validation](#validation-checklist).

---

## Workflow: Semantic Model AI Readiness

**When:** prep for Fabric Copilot, Power BI Data Agent, conversational BI. Triggers: "Copilot readiness", "AI readiness", "Prep for AI", "prepare model for Copilot".

Load [semantic-model-ai-readiness.md](./references/semantic-model-ai-readiness.md) first.

1. **Scope & context** - `ask_user`: consumption mode (reports only / conversational BI / both) + model stability (*When to Apply*). Collect business context (process, key metrics, common NL questions, vocabulary). Never invent.
2. **Connect & inventory** - [§Connecting](#connecting-to-a-semantic-model); contents + source (PBIP / Fabric workspace / Desktop-only).
3. **Evaluate & route** - [Readiness Checklist](./references/semantic-model-ai-readiness.md#readiness-checklist) in order; classify each gap per [Supported Editing Routes](./references/semantic-model-ai-readiness.md#supported-editing-routes) (agent-editable TOM metadata vs AI artifacts user sets in Power BI "Prep data for AI" UI).
4. **Present findings** by severity, tagged agent-applicable vs user-action-required. Wait for approval.
5. **Apply approved** - TOM fixes via [Modify](#workflow-modify-an-existing-model); AI instructions, AI Data Schema, Verified Answers → user configures in Power BI "Prep data for AI" UI; offer suggestions (readiness ref) only if user agrees; Desktop-only PBIX → instruct user.
6. **Save, validate, live test** - [§Saving](#saving-changes-to-a-semantic-model) + [§Validation](#validation-checklist); advise user to test representative NL prompts in Copilot / Data Agent + iterate.

---

## Workflow: Export to PBIP

**When:** export/save to PBIP folder, or no Fabric workspace to deploy to (e.g. after in-memory build).

> **Key fact:** export yields TMDL only, NOT PBIP scaffold (Report folder, `definition.pbism`, `definition.pbir`, `.pbip`). Scaffold first, else Desktop can't open it.

Load + follow [pbip.md](./references/pbip.md).

1. **Target** - `ask_user`: folder path + model name. Folder only → model folder name = database name.
2. **Scaffold** - per [pbip.md](./references/pbip.md): `<Name>.SemanticModel/` (`definition/` + `definition.pbism`), `<Name>.Report/` (`definition/` + `definition.pbir` w/ `byPath`), `<Name>.pbip`. Create missing.
3. **Export TMDL** → `<Name>.SemanticModel/definition/`, per [§Tools](#tool-selection-priority):
   - **Tier 1 (MCP)** - MCP export/save on live model.
   - **Tier 2 (Fabric, no MCP)** - `getDefinition` ([semantic-model-rest-api.md](./references/semantic-model-rest-api.md)) → write parts.
   - **TMDL already on disk** - copy/move into `definition/`.
4. **Validate** - `definition/` has ≥ `model.tmdl` + table `.tmdl`; `definition.pbism`, `<Name>.Report/definition.pbir` (`byPath` → `../<Name>.SemanticModel`), `<Name>.pbip` exist + cross-reference correctly.

---

## Workflow: Deploy to Fabric

**When:** deploy/publish to Fabric workspace.

> **Hard rule — OVERRIDES [§Tools](#tool-selection-priority).** Never default to MCP because available. Path set by **model source**, not connected tools. PBIP/TMDL on disk → **MUST** use Fabric REST API, even w/ active MCP session.

Decision tree (top-down, first match wins, exactly one):

1. **PBIP / TMDL files on disk?**
   → **YES — Fabric REST API**: `az rest` `createItemWithDefinition` (new) / `updateDefinition` (existing). Load [semantic-model-rest-api.md](./references/semantic-model-rest-api.md).
   - Why: more reliable, faster, no needless MCP load-then-push.
   - **Do NOT** open PBIP in MCP then deploy via MCP (explicit anti-pattern).
2. **Model live in MCP session** (e.g. built in-memory / edited via MCP) **w/o PBIP/TMDL files?**
   → MCP deploy w/ target workspace + model name.
3. **Live in Desktop, no PBIP?**
   → MCP Deploy if connected to Desktop; no MCP → user saves as PBIP, restart at step 1.

Verify: list workspace `SemanticModel` items.

> **Deploy exactly once; NOT idempotent.** Retry → *second* same-named model → later deploys fail w/ `There are multiple datasets named '<name>'`. On that error do NOT retry blindly: list workspace semantic models, show the same-named duplicates to the user and **stop**; delete only the ones the user explicitly approves, then deploy once from clean state. Same name may already exist → check first + ask user how to proceed before the single deploy. Never delete a model without explicit approval.

---

## Workflow: Refresh Semantic Model

**When:** refresh model data.

Live model only (Desktop or Fabric Service); local TMDL → deploy first.

Per [§Tools](#tool-selection-priority):

- **Power BI Desktop**: Tier 1 (MCP Refresh) only.
- **Fabric Service**: Tier 1 (MCP Refresh) or fallback Power BI Enhanced Refresh API ([semantic-model-rest-api.md](./references/semantic-model-rest-api.md)).

Credential error → **stop immediately**; user configures data source connections manually in Power BI Service. Never retry or work around credential errors programmatically.

---

## Workflow: Manage Semantic Model in Fabric

**When:** data sources, parameters, permissions in Fabric Service.

> **Hard rule — OVERRIDES [§Tools](#tool-selection-priority).** No default to MCP (Tier 1); prefer `az rest` + REST APIs.

### Data Sources & Parameters

Get/update via Power BI REST: [semantic-model-rest-api.md](./references/semantic-model-rest-api.md#data-sources--parameters-power-bi-datasets-api).

### Permissions

List/grant/update dataset user permissions via Power BI REST: [semantic-model-rest-api.md](./references/semantic-model-rest-api.md#permissions-power-bi-datasets-api).

### Connection Binding

Load + follow [connection-binding.md](./references/connection-binding.md) (prereqs, `bindConnection`, discover → match → bind → validate, `connectivityType` values, unbind, troubleshooting).

Key rules:

- Fabric **Bind Semantic Model Connection** REST API (supersedes legacy Power BI `BindToGateway`).
- **One bind request per data source reference**; no bulk.
- `List Item Connections` → match `connectionDetails` vs `List Connections` → target `id`. No match → create connection first.
- Validate: re-list item connections + refresh.

---

## Validation Checklist

After any create/modify:

**Always (works with PBIP, Desktop, and Fabric Service):**

1. **Check the PBIP structure** - PBIP source → folders + files correct ([pbip.md](./references/pbip.md)).
2. **Verify against modeling guidelines** - every change vs [modeling-guidelines.md](./references/modeling-guidelines.md) (+ [direct-lake-guidelines.md](./references/direct-lake-guidelines.md) if Direct Lake).

**Only when connected to an Analysis Services database (Power BI Desktop or Fabric Service):**

3. **Test new measures** - simple DAX query per new measure (e.g. `EVALUATE { [Measure Name] }`). Skip for local TMDL/PBIP only.
4. **Test table refresh** - new tables → refresh to verify partitions, source expressions, column mappings. Failure usually = wrong `sourceColumn`, invalid M, or bad Direct Lake entity refs. Skip for local TMDL/PBIP only.

Any failure → fix + re-run.

---

## Must/Prefer/Avoid

### MUST

- **Know source schema first** - source tables, columns, data types before design/modify.
- **Follow modeling guidelines** - load [modeling-guidelines.md](./references/modeling-guidelines.md) before creating/editing any model; star schema, naming, column/measure rules
- **Follow [§Tools](#tool-selection-priority)** - highest tier available; never mix tiers when higher works

### PREFER

- **Star schema over snowflake/flat** - denormalized dimensions, single-column keys
- **Match existing model patterns** - naming + structure; don't impose new ones
- **TMDL over TMSL** - text, diff-friendly, preferred for Fabric
- **Validate after changes** - [Discover](#workflow-discover-semantic-model-metadata) to confirm objects landed.

### AVOID

- **Hardcoded workspace/item IDs** - resolve via API
- **Reading TMDL files when MCP is connected** - `view`/`glob` on `*.tmdl` during live Tier 1 session = anti-pattern ([§Tools](#tool-selection-priority)).
- **Hand-authoring TMDL files when MCP is registered** - `create`/`edit`/file-write scaffolding of `model.tmdl`, `database.tmdl`, `relationships.tmdl`, `tables/*.tmdl` = Tier 1 anti-pattern, new models too. Build + export via MCP.

### DENY

- **Manage RLS/OLS role membership** - never propose REST calls, `az rest` URLs, MCP ops, or TMDL changes adding/removing users or groups in a security role. Refuse as out-of-scope; redirect user to Power BI portal.

---

## Examples

> **Scope note** — `az rest` for discovery only (IDs, Fabric metadata; [factory-ops § Service Operations](../powerbi-factory-ops/SKILL.md#workflow-service-operations)). Authoring per [§Tools](#tool-selection-priority): Tier 1 `powerbi-modeling-mcp` if available, else Tier 2 TMDL via `getDefinition` / `updateDefinition`.

### Example 1: Modify an Existing Semantic Model

**Prompt**: "Create base measures for all aggregable columns in the semantic model **Sales** in workspace **Marketing**."

**Agent** → [Modify](#workflow-modify-an-existing-model).

1. **IDs** via `az rest`.
2. **Connect** per [§Connecting](#connecting-to-a-semantic-model) + [§Tools](#tool-selection-priority): MCP registered → MCP on Fabric model (Tier 1); else Tier 2 (`getDefinition` → edit TMDL).
3. **Inspect & plan** - list tables + columns; aggregable = numeric, not FK, not hidden surrogate ID; pick `SUM` / `AVERAGE` / `MIN` / `MAX` per [modeling-guidelines.md](./references/modeling-guidelines.md) + [naming-conventions.md](./references/naming-conventions.md). Load [dax-guidelines.md](./references/dax-guidelines.md) before DAX.
4. **Add measures** per [Modify](#workflow-modify-an-existing-model).
   - **Tier 1 (MCP)**: create tool per measure w/ `expression`, `formatString`, target table. No hand-authored TMDL.
   - **Tier 2 (no MCP)**: edit table `.tmdl` + round-trip via `updateDefinition`.
5. **Save & validate** per [§Saving](#saving-changes-to-a-semantic-model).

---

### Example 2: Create a New Semantic Model from a Fabric Lakehouse

**Prompt**: "Create a new Power BI semantic model in workspace **Marketing**, using the **SalesLakehouse** in the same workspace as the data source."

**Agent** → [Create](#workflow-create-new-semantic-model).

1. **Workspace + lakehouse IDs** via `az rest`.
2. **Lakehouse schema** - tables + columns via Lakehouse OneLake APIs or SQL Endpoint; names + data types drive table/column defs + partition metadata.
3. **Tier** per [§Tools](#tool-selection-priority): prefer Tier 1 (`powerbi-modeling-mcp`) for full build; Tier 2 (PBIP/TMDL scaffold → deploy) only w/o MCP.
4. **Build** per [Create](#workflow-create-new-semantic-model) - OneLake → **Direct Lake** (load [direct-lake-guidelines.md](./references/direct-lake-guidelines.md) + [modeling-guidelines.md](./references/modeling-guidelines.md)). Star schema, then:
   - Empty database.
   - One shared named expression for lakehouse connection.
   - Per table: `EntityPartitionSource` (mode `directLake`) → columns mapped to lakehouse → relationships → measures.
5. **Deploy** per [Deploy](#workflow-deploy-to-fabric):
6. **Validate** per [§Validation](#validation-checklist) - model in workspace; initial refresh confirms Direct Lake column mappings.

---

### Example 3: Bind a Semantic Model to a Fabric Connection

**Prompt**: "Bind semantic model **Sales** in workspace **Marketing** to the **sql-prod** connection."

**Agent** → [§Connection Binding](#connection-binding). **No MCP** - overrides [§Tools](#tool-selection-priority); REST-only.

1. **Workspace + model IDs** via `az rest`.
2. **Target connection** - match server name:

   ```bash
   SERVER="sql-prod"
   CONN_ID=$(az rest --method get --resource "https://api.fabric.microsoft.com" \
     --url "https://api.fabric.microsoft.com/v1/connections" \
     --query "value[?connectionDetails.path | contains(@, '$SERVER')] | [0].id" -o tsv)
   ```

   No match → **stop**; user creates one first per [connection-binding.md](./references/connection-binding.md).
3. **Bind** per [§Connection Binding](#connection-binding) + [connection-binding.md](./references/connection-binding.md) (discover → match → bind → validate):
   - List data source refs (`List Item Connections`).
   - Each ref whose `connectionDetails` matches `$CONN_ID` → Fabric `bindConnection`, **one request per data source reference** (no bulk).
4. **Validate** - re-list item connections; prompt user to refresh per [Refresh](#workflow-refresh-semantic-model). Credential errors → stop; user goes to Service portal (TROUBLESHOOTING).

---

## TROUBLESHOOTING

| Symptom                              | Fix                                                                                                                   |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| MCP connection failure               | Fall back to TMDL editing (§Tools); tell user.                                                                        |
| TMDL validation errors               | Read error, fix syntax, re-validate; load [tmdl-guidelines.md](./references/tmdl-guidelines.md).                      |
| `403 Forbidden` / `identity None`    | Needs Contributor+ - stop immediately. No retry.                                                                      |
| `401 Unauthorized`                   | Fix `--resource` audience once ([semantic-model-rest-api.md](./references/semantic-model-rest-api.md)). Persists w/ right audience → missing permissions - stop + tell user. No retry-loop. |
| `202 Accepted` but no result         | Poll LRO to completion.                                                                                               |
| Parts missing after updateDefinition | Must send ALL parts - modified + unmodified.                                                                          |
| Refresh credential error             | User configures in Service portal. No retry.                                                                          |
| DAX errors in measures               | Check column/table refs (case-sensitive); referenced objects exist.                                                   |
| Deployment failure                   | Check workspace permissions, compatibility level, Direct Lake expression source refs.                                 |
| Missing data source                  | Verify M parameters / named expressions.                                                                              |
