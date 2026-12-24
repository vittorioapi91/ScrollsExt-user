---
id: scrollsext-user.architecture.personal-board-library
title: Personal board library
kind: architecture
summary: How user Workspace boards are stored as folder JSON, how ids and order work, and how this overlay relates to Scrolls and ScrollsExt.
status: active
covers:
  - boards/order.json
  - boards/untitled/untitled.json
contracts:
  - direction: inbound
    peer: Scrolls
    protocol: json
    interface: "linked-repo Contents API and Git Data API consume board shells, widgets, and order.json"
  - direction: inbound
    peer: ScrollsExt
    protocol: json
    interface: "canonical catalog uses the same boards/{handle}/{handle}.json + widgets/*.json layout"
depends_on:
  - scrollsext-user.index
  - scrollsext-user.operations.board-sync
  - scrolls.architecture.ecosystem
  - ifp.ecosystem.contracts
---

# Personal board library

A ScrollsExt-user repository is a **Git-backed named-board library**. Scrolls treats the linked repo as source of truth for My boards after GitHub link. The package shape is the same one ScrollsExt uses for default boards.

## Folder layout

Every board is a **folder**. Single-file packages that nest widgets inside one JSON document are unsupported.

```text
boards/order.json
boards/{handle}/{handle}.json
boards/{handle}/widgets/{widget}.json
boards/index.json                 # optional listing; generated on ScrollsExt main
```

| Path | Role |
|------|------|
| `boards/{handle}/{handle}.json` | Board shell. `widgets` stays `[]`. Widget order lives in `widgetFiles` and `tabs[].widgetFiles`. |
| `boards/{handle}/widgets/*.json` | One full widget object per file. |
| `boards/order.json` | Durable My boards order. Contents API and `readdir` have no stable list order. |
| `boards/index.json` | Library listing (`version`, `boards[]` with `handle`, `name`, `boardFile`). ScrollsExt regenerates this on `main`. This checkout does not currently contain it. User import lists `boards/` directories, so a missing index still lists folders. |

Handle slugs come from the named-board name (`slugifyWorkspaceBoardName` in Scrolls `shared/workspace/board-folder.ts`). The folder name, the shell filename, and `library.handle` stay aligned.

## Current library

SpannerCG currently indexes two JSON modules in this repo:

| Indexed path | Contents |
|--------------|----------|
| `boards/order.json` | `boardIds`: `7d51dddf-36ea-4b52-96fb-96938c5c8fe8` |
| `boards/untitled/untitled.json` | Empty `schemaVersion` 3 board titled Untitled |

The untitled shell keeps `widgets: []` and empty `widgetFiles`. There is no `widgets/` directory because the board has no widgets. `library.description` is `It's a debug board.` `library.iconId` is `ghost-sleepy-cobalt`.

## Identifiers

Two ids live on each board package. They are not interchangeable.

| Field | Meaning | Current untitled value |
|-------|---------|------------------------|
| shell `id` | Workspace board document id | `78569355-9f7c-4046-8ec5-dd579f119afb` |
| `library.id` | Named-board library id | `7d51dddf-36ea-4b52-96fb-96938c5c8fe8` |

`boards/order.json` lists **library ids**. Scrolls writes `order.json` from `NamedWorkspaceBoard.id`, which is the same value stored in `library.id`. SpannerCG records `order.json` `boardIds[]` as unresolved `scrolls.board.{id}` references.

## Board shell contract

The live untitled shell shows the required skeleton:

- `schemaVersion` (currently `3`)
- `id`, `title`, `notes`, `revolved`, `widgetsPerRow`, `rows`
- `instruments`, `widgets` (always empty on disk), `tabs`, `activeTabId`
- `links`, `views`, `updatedAt`, `widgetFiles`
- `library`: `id`, `name`, `handle`, `description`, `iconId`, `createdAt`, `updatedAt`

Each tab repeats layout fields and its own `widgetFiles` basenames so multi-tab restore can reassemble widgets from `widgets/`. Scrolls `splitWorkspaceBoardFolder` writes this shape: widgets move out of the shell, tab `widgets` arrays empty, and `widgetFiles` records the basenames.

Widget files, when present, carry `type`, series identifiers, and layout. SpannerCG walks `/widgets/` JSON for `type`, `provider`, `seriesId`, `series`, `seriesKey`, and `source`.

## Relationship to Scrolls and ScrollsExt

```mermaid
flowchart LR
  UserRepo["ScrollsExt-user boards/"]
  Catalog["ScrollsExt boards/"]
  BFF["Scrolls Workspace BFF"]
  Desk["My boards / desk"]

  Catalog -->|"defaults rail + select copy"| BFF
  UserRepo -->|"linked-repo sync + Import"| BFF
  BFF --> Desk
  BFF -->|"GitHub App commit"| UserRepo
```

- **ScrollsExt** is the canonical catalog Scrolls offers as defaults. Selecting a default copies it into My boards as a **new** board with a fresh id.
- **ScrollsExt-user** (or any linked `scrollsext-*` / user GitHub repo of this layout) is the personal overlay. After link, Scrolls hydrates My boards from that repo and commits saves back through the GitHub App.
- Scrolls never treats this repo as a datalake. Series values still come from IDP through the BFF. Board JSON only stores widget bindings and layout.

Schema ownership for parse/split/validate lives in Scrolls `shared/workspace/`. This repo stores the JSON instances.

## Invariants

- Board shells keep `widgets: []`. Widget bodies live under `widgets/`.
- Folder handle, shell filename, and `library.handle` match.
- `order.json` `boardIds` are library ids and should list every library board once.
- Empty boards may omit `widgets/` until the first widget is saved.
- SpannerCG coverage for this repo is `boards/**/*.json` only. Markdown under `docs/` is knowledge, not a graph module.
