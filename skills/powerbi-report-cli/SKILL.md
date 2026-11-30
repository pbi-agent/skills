---
name: powerbi-report-cli
description: "Plan, design, author, preview, publish, and manage Power BI reports across requirements, page design, local PBIR/PBIP edits, validation, screenshots, Fabric upload/download, and rebinding. Use for report lifecycle work; use powerbi-semantic-model for model or DAX changes. Triggers: plan Power BI report, design report page, edit PBIR, preview PBIP, publish report, rebind report"
metadata:
  version: 1.0.5
---

> **CRITICAL NOTES**
> 1. Workspace ID from name: list workspaces → JMESPath filter.
> 2. Item ID from workspace ID + type + name: list items of type → JMESPath filter.
> 3. `powerbi-report-cli` = report artifact (requirements, design, PBIR/PBIP
>    page + visual edits, preview, publishing). Model, measure, DAX →
>    semantic-model skill.

# Power BI Reports - CLI Skill

Report lifecycle: requirements/scope, design, local PBIR/PBIP authoring +
preview, report-item transport ↔ Microsoft Fabric.

**Mode dispatcher**, no procedures. Pick mode → read its reference end to end
before acting (workflow, commands, payloads, templates, failure rules).

## Mode Selection

| Mode | Use when request... | Existing route examples | Read first |
|---|---|---|---|
| `planning` | creates new report/dashboard; needs requirements, model/dependency inspection, scope, page plan, approval before implementation | create a report, build a dashboard, create from a semantic model, plan then implement, walk me through creating a report | [references/planning.md](references/planning.md), then [references/planning-part-02.md](references/planning-part-02.md) |
| `design` | decides look: tone, signature, page archetype, chart type, layout, color, typography, theme direction, accessibility, brand application, redesign, critique | design a Power BI report, make the dashboard professional, choose a chart, apply a brand, redesign the report, create a design brief | [references/design.md](references/design.md) |
| `authoring` | reads/edits local PBIR/PBIP, validates, previews, captures screenshots | edit PBIR, create/add a report page or visual, format a visual, add filters/slicers/bookmarks/themes, validate PBIR, preview/reload/screenshot in Desktop or service | [references/authoring.md](references/authoring.md) |
| `management` | moves report definition ↔ Fabric or manages workspace report item | publish/upload/download PBIR or PBIP, list reports, get/update/delete a report, rebind a report | [references/management.md](references/management.md) |

## Mode Boundary Rules

- Classify by **intent**, not by open file/tool.
- `design` decides look (e.g. chart type); `authoring` writes PBIR (e.g.
  `visual.json`).
- Restyle existing local report = `authoring`, even in design language;
  `design` only for advice/contract w/o file change.
- `authoring` = local files + preview/validation, no publish.
- `management` = transport + Fabric report items; never authors PBIR.
- `planning` = guided requirements→approval for new report; focused edit to
  existing report → `authoring`.

Greenfield order:

```text
planning -> design -> authoring -> management
```

One mode at a time; announce each switch, read new mode reference first.
`planning` approval gate = turn boundary: never build or publish until user
explicitly approves locked spec in a later reply.

> **GREENFIELD APPROVAL BARRIER — MANDATORY.** New-report request to plan,
> build and/or publish w/o locked spec approved in a prior reply → phase
> `approval_pending`, `planning` only. Do not: load `authoring`/`management`,
> edit/scaffold PBIR or semantic-model files, generate synthetic data, call
> Fabric write APIs, publish. Persist `_brief/report-spec.md`, ask explicit
> approval, end turn. Build/publish wording = future scope, not approval.

## Required Deliverable by Mode

| Mode | Completion requirement |
|---|---|
| `planning` | Persist `_brief/report-spec.md` or user-named equivalent, ask explicit approval, stop before implementation. |
| `design` | Full `Design Brief:` contract incl. `design_identity` + page archetype/layout contract per page. No PBIR edits, no Fabric API calls. |
| `authoring` | Persist requested PBIR/PBIP changes, validate each logical batch, complete selected preview + screenshot-review workflow per authoring reference. No publish. |
| `management` | Complete requested Fabric report op incl. LRO polling + documented readback verification. |

## Rules

### MUST

- Narrowest mode fully covering request.
- Read `references/<mode>.md` end to end before first command/edit in mode.
  Loaded mode routes one narrow cross-mode op to a named topic reference → that
  = full handoff; no target umbrella file unless work expands.
- `planning`: also `references/planning-part-02.md` before
  `_brief/report-spec.md` (design contract + approval checks).
- Multi-turn: compact state (workspace/item/model IDs, local + downloaded
  paths, references read); reuse unless user asks fresh query or value
  invalidated.
- Keep every arg + safety boundary of selected mode.
- Crossing boundary → announce + switch mode explicitly.
- `powerbi-report-author` CLI metadata/validation; never guess PBIR schemas,
  roles, formatting props, selectors, enums.
- Local edits stay local unless user explicitly requests publishing.
- Fabric workspace/item IDs via list + filter, never guessed.
- Deliver requested artifact; reading/summarizing reference ≠ done.

### PREFER

- Infer facts in prompt, model, PBIP, prior approved spec; don't re-ask.
- Load only selected mode + relevant topic references; reuse loaded ones; new
  one only if op or observed mismatch needs it.
- Keep user's project structure, schemas, host, op, binding, delivery target
  unless mode explicitly requires change.

### AVOID

- Acting w/o reading selected mode reference.
- Re-reading dispatcher/mode/topic file already read just because turn advanced.
- Retired sibling skill names (planning, design, authoring, management = modes).
- PBIR edits or Fabric APIs in `planning`/`design`.
- Publishing from `authoring`; authoring PBIR from `management`.
- Bypassing planning approval gate because request also said build/publish.

<!-- BEGIN GENERATED REFERENCE INDEX -->
## Complete Reference Index

Open every relevant reference directly from this index. Files named `part-XX` continue the named topic.

### Authoring

- [`authoring/authoring-workflows`](references/authoring/authoring-workflows.md)
- [`authoring/bookmark`](references/authoring/bookmark.md)
- [`authoring/button-part-02`](references/authoring/button-part-02.md)
- [`authoring/button-part-03`](references/authoring/button-part-03.md)
- [`authoring/button`](references/authoring/button.md)
- [`authoring/card-part-02`](references/authoring/card-part-02.md)
- [`authoring/card-part-03`](references/authoring/card-part-03.md)
- [`authoring/card`](references/authoring/card.md)
- [`authoring/cartesian-part-02`](references/authoring/cartesian-part-02.md)
- [`authoring/cartesian-part-03`](references/authoring/cartesian-part-03.md)
- [`authoring/cartesian-part-04`](references/authoring/cartesian-part-04.md)
- [`authoring/cartesian`](references/authoring/cartesian.md)
- [`authoring/color-strategy`](references/authoring/color-strategy.md)
- [`authoring/conditional-formatting-part-02`](references/authoring/conditional-formatting-part-02.md)
- [`authoring/conditional-formatting-part-03`](references/authoring/conditional-formatting-part-03.md)
- [`authoring/conditional-formatting-part-04`](references/authoring/conditional-formatting-part-04.md)
- [`authoring/conditional-formatting-part-05`](references/authoring/conditional-formatting-part-05.md)
- [`authoring/conditional-formatting-part-06`](references/authoring/conditional-formatting-part-06.md)
- [`authoring/conditional-formatting-part-07`](references/authoring/conditional-formatting-part-07.md)
- [`authoring/conditional-formatting`](references/authoring/conditional-formatting.md)
- [`authoring/custom-visuals`](references/authoring/custom-visuals.md)
- [`authoring/expressions`](references/authoring/expressions.md)
- [`authoring/field-parameters`](references/authoring/field-parameters.md)
- [`authoring/filter-pane`](references/authoring/filter-pane.md)
- [`authoring/filters`](references/authoring/filters.md)
- [`authoring/formatting-overview`](references/authoring/formatting-overview.md)
- [`authoring/formatting-part-02`](references/authoring/formatting-part-02.md)
- [`authoring/formatting`](references/authoring/formatting.md)
- [`authoring/image`](references/authoring/image.md)
- [`authoring/kpi`](references/authoring/kpi.md)
- [`authoring/map`](references/authoring/map.md)
- [`authoring/model-binding`](references/authoring/model-binding.md)
- [`authoring/page-formatting`](references/authoring/page-formatting.md)
- [`authoring/powerbi-desktop`](references/authoring/powerbi-desktop.md)
- [`authoring/powerbi-report-author-cli-part-02`](references/authoring/powerbi-report-author-cli-part-02.md)
- [`authoring/powerbi-report-author-cli`](references/authoring/powerbi-report-author-cli.md)
- [`authoring/preview-part-02`](references/authoring/preview-part-02.md)
- [`authoring/preview-part-03`](references/authoring/preview-part-03.md)
- [`authoring/preview-part-04`](references/authoring/preview-part-04.md)
- [`authoring/preview`](references/authoring/preview.md)
- [`authoring/re-theming-part-02`](references/authoring/re-theming-part-02.md)
- [`authoring/re-theming-part-03`](references/authoring/re-theming-part-03.md)
- [`authoring/re-theming`](references/authoring/re-theming.md)
- [`authoring/screenshot-review`](references/authoring/screenshot-review.md)
- [`authoring/shape`](references/authoring/shape.md)
- [`authoring/slicers-part-02`](references/authoring/slicers-part-02.md)
- [`authoring/slicers`](references/authoring/slicers.md)
- [`authoring/table`](references/authoring/table.md)
- [`authoring/textbox`](references/authoring/textbox.md)
- [`authoring/theming-part-02`](references/authoring/theming-part-02.md)
- [`authoring/theming`](references/authoring/theming.md)
- [`authoring/version-control`](references/authoring/version-control.md)

### Design

- [`design/accessibility`](references/design/accessibility.md)
- [`design/anti-patterns`](references/design/anti-patterns.md)
- [`design/archetype-composition`](references/design/archetype-composition.md)
- [`design/archetypes/analytical-canvas`](references/design/archetypes/analytical-canvas.md)
- [`design/archetypes/comparative-benchmark-part-02`](references/design/archetypes/comparative-benchmark-part-02.md)
- [`design/archetypes/comparative-benchmark`](references/design/archetypes/comparative-benchmark.md)
- [`design/archetypes/executive-summary`](references/design/archetypes/executive-summary.md)
- [`design/archetypes/narrative-story`](references/design/archetypes/narrative-story.md)
- [`design/archetypes/operational-monitor`](references/design/archetypes/operational-monitor.md)
- [`design/brownfield`](references/design/brownfield.md)
- [`design/chart-selection`](references/design/chart-selection.md)
- [`design/color`](references/design/color.md)
- [`design/design-brief-part-02`](references/design/design-brief-part-02.md)
- [`design/design-brief`](references/design/design-brief.md)
- [`design/interactivity`](references/design/interactivity.md)
- [`design/layout`](references/design/layout.md)
- [`design/pre-flight-checklist`](references/design/pre-flight-checklist.md)
- [`design/signatures`](references/design/signatures.md)
- [`design/tone-catalog`](references/design/tone-catalog.md)
- [`design/typography`](references/design/typography.md)
- [`design/visual-cookbook-part-02`](references/design/visual-cookbook-part-02.md)
- [`design/visual-cookbook`](references/design/visual-cookbook.md)

### Mode Guides

- [`authoring-part-02`](references/authoring-part-02.md)
- [`authoring-part-03`](references/authoring-part-03.md)
- [`authoring-part-04`](references/authoring-part-04.md)
- [`authoring`](references/authoring.md)
- [`design`](references/design.md)
- [`management-part-02`](references/management-part-02.md)
- [`management-part-03`](references/management-part-03.md)
- [`management-part-04`](references/management-part-04.md)
- [`management`](references/management.md)
- [`planning-part-02`](references/planning-part-02.md)
- [`planning`](references/planning.md)

<!-- END GENERATED REFERENCE INDEX -->

## Examples

| User request | Mode |
|---|---|
| "Create a new executive report from this semantic model." | `planning` |
| "Design an operational page and choose the right charts." | `design` |
| "Add a KPI page to this PBIP, validate it, and take screenshots." | `authoring` |
| "Publish this local PBIP to my Fabric workspace and rebind it." | `management` |

## Route Compatibility

Explicit mode aliases (4 legacy route surfaces):

| Mode | Preserved route phrases |
|---|---|
| `planning` | create a report; build a report; create a dashboard; create a new report from scratch; create a report from a semantic model or dataset link; build a report for this model; make me a dashboard; plan then implement; walk me through creating a report |
| `design` | design Power BI report; make dashboard look professional; choose chart type; apply brand to report; redesign report; create design brief; Power BI report design archetype |
| `authoring` | edit PBIR; create Power BI report page; add visual to PBIP; format report visual; validate Power BI report; preview Power BI report; Power BI Desktop preview status; preview report in service; preview report in browser; screenshot report page; screenshot all report pages; list preview hosts; implement dashboard in PBIP; add dashboard visuals to report; implement an approved PBIP report spec; edit PBIR pages/visuals; edit a Power BI report |
| `management` | upload PBIR report definition; upload Power BI report; download PBIR definition; publish PBIR definition; publish Power BI report to Fabric; manage Power BI reports; list workspace reports |
