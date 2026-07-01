# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is **not a conventional software project** — there is no build system, package manager, test suite, or backend. It is a design/prototyping workspace for "승정 ERP" (Seungjeong ERP), a manufacturing ERP/MES system for an auto-parts plant. The deliverables are **self-contained, single-file HTML documents** (inline `<style>` + inline `<script>`, no external dependencies, no bundler) that serve as either:

1. **Working prototypes** of the ERP UI (client-side only, data persisted to `localStorage`), or
2. **Design/reference documents** rendered as browsable HTML (menu trees, linkage tables, code-system diagrams, glossaries).

There is no git repo initialized in this directory. Treat each `.html` file as an independent artifact — editing one does not require touching the others unless the task is explicitly about reconciling them.

## Working with these files

- Open a file directly in a browser to view/test it — there is no dev server or build step. Since HTML/CSS/JS are inline, changes are visible on a plain page reload.
- Files are large (the CSS `:root` block + a big inline `<script>`); use targeted `Grep`/`Read` with line ranges instead of loading whole files into context. In particular, **`seungjeong_erp_prototype_v378.html` (root and under `V378 연계표/`) is ~52MB** — do not read it in full; grep for specific function/section names first.
- All UI text, comments, and data are in Korean. Preserve Korean labels/terminology exactly when editing — module and field names (e.g. `WO_LIST`, `PROD_RESULT`, `BOM_DATA`) are meaningful identifiers referenced across files and must stay consistent.
- Styling convention across nearly all files: a dark GitHub-like theme via CSS custom properties on `:root` (`--bg`, `--panel`, `--border`, `--text`, `--muted`, `--accent`, etc.), font stack `"Pretendard","Apple SD Gothic Neo","Malgun Gothic",sans-serif`, and monospace `"JetBrains Mono"` for codes/numbers. Match this palette/pattern when adding new UI.

## Architecture of the working prototypes (e.g. `SEUNGJEONG_ERP_V379.html`)

These are small single-page apps built with vanilla JS (no framework). The pattern to know before editing one:

- **`NAV`** — an array of groups (`g`), each containing screens (`sc`) with `{id, name, origin, impl, col, v378, rev, plan}`. `id` is the hash-route key, `impl` selects which `render*()` function draws the screen, `col` is the logical data-collection name in `DB`, `origin` marks provenance (`'v378'`, `'rev'`, `'both'`) used for badges/filtering.
- **`LINKS`** — an array of `[fromScreenId, toScreenId, kind, label]` tuples describing cross-module data/process linkages (`kind` ∈ `flow|auto|block|base`, decoded via `KN`). `linkPanel(id)` renders incoming/outgoing links for a screen using this table.
- **`DB`** — a tiny localStorage-backed store: `DB.load()/save()/all(collection)/set()/add()/remove()`, keyed under a version-specific `KEY` (e.g. `SEUNGJEONG_V379_DB`). `DB.seedIfEmpty()` seeds demo rows on first load. Cross-version data import (e.g. `importV378()`) reads another version's `localStorage` key (e.g. `SEUNGJEONG_ERP_DB`) directly.
- **Routing**: `location.hash` drives `route()` → looks up the screen in `screenById` → calls `renderScreen(s)`, which switches on `s.impl` to the matching `render*()` function (`renderHome`, `renderSales`, `renderWO`, `renderResult`, `renderQuality`, `renderShip`, `renderMaterial`, `renderCost`, `renderDash`, `renderMasterItem`, `renderMasterBom`, `renderPreview` — a generic fallback for unimplemented screens, `renderPlan` — a placeholder for planned/未 modules).
- **Roles**: `ROLE` (선택된 역할: 대표이사/관리자/생산/품질/관리/조회) gates which nav groups are visible via `RG` (role→allowed group list) and `allowG()`; `readOnly()` gates write actions for the 조회 (view-only) role.
- When adding a new module/screen: add an entry to `NAV` with a unique `id`, add a `render*()` function, wire it into the `renderScreen()` switch, and add any relevant rows to `LINKS` for connected screens.

## Relationship between the documents

Several versions/lineages exist and are cross-referenced by module code (e.g. `m01`–`m19`, `v378` id) rather than by file location:

- **v378** — the original, feature-oriented prototype (13 modules / 65 data collections), e.g. `seungjeong_erp_prototype_v378.html`.
- **REV25** — a later, flow-oriented redesign (19 modules / ~50 linkages), documented in `통합설계 연계표/승정MES_설계구성도_REV25.html` and the linkage/diagram files.
- **V379** — the current "혼합형" (hybrid) merge of v378 + REV25, deduplicating modules and reusing v378's real collection names/fields for data compatibility (see `SEUNGJEONG_ERP_V379.html` and `옵시디언/SEUNGJEONG_ERP_V379_OBSIDIAN REV2.html`, a graph-style editor for the same nav/link model).
- Reference/design documents (`승정ERP_종합안내서.html`, `승정ERP_통합설계_v1.html`, `통합설계 연계표/승정ERP_설계기준_v1.html`, `승정ERP_BOM_LIST.html`) describe design rules, menu structure, BOM data, and a beginner's guide — consult these to understand *why* a module/field/linkage exists before changing prototype behavior that touches it.

When a task involves changing a module's fields, id, or linkage, check whether the same id/module appears in the linkage-table or design-doc files and keep them consistent, since these documents are the source of truth for the data model even though there is no shared runtime between them.
