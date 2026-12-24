---
id: scrollsext-user.index
title: ScrollsExt-user
kind: index
summary: User-owned Scrolls Workspace board overlay stored as folder JSON packages under boards/.
status: active
covers:
  - boards/order.json
  - boards/untitled/untitled.json
contracts:
  - direction: inbound
    peer: Scrolls
    protocol: json
    interface: "Workspace GitHub App reads and writes boards/**/*.json on the linked user repo"
  - direction: inbound
    peer: ScrollsExt
    protocol: json
    interface: "same board/widget folder schema as the canonical catalog"
depends_on:
  - scrollsext-user.architecture.personal-board-library
  - scrollsext-user.operations.board-sync
  - scrolls.architecture.ecosystem
  - ifp.ecosystem.contracts
---

# ScrollsExt-user

ScrollsExt-user is the **user-owned board overlay** for [Scrolls](repo:scrolls/index.md) Workspace. Each linked GitHub repository of this shape stores named boards as folder packages. Scrolls reads and writes those packages through the Workspace GitHub App. The JSON schema matches the canonical catalog in [ScrollsExt](repo:scrollsext/index.md).

This checkout currently holds one empty debug board, `untitled`, plus library order in `boards/order.json`. SpannerCG indexes `boards/**/*.json` only.

Start with [personal board library](architecture/personal-board-library.md), then [board sync](operations/board-sync.md). Git `docs/` is the living knowledge base. Wiki.js, when published, is a disposable renderer of this tree.

## Owns

- Folder packages under `boards/{handle}/{handle}.json` and `boards/{handle}/widgets/{widget}.json`
- Library display order in `boards/order.json` (`boardIds[]` of named-board library ids)
- Optional generated listing `boards/index.json` when a `board-validate` workflow on `main` regenerates it
- User-authored board and widget JSON that Scrolls imports after the last-editor gate

## Does not own

- Product UI, BFF, Auth.js, Workspace runtime, and import validation orchestration (`Scrolls`)
- Canonical default board catalog offered on the Welcome Defaults rail (`ScrollsExt`)
- Board schema TypeScript, last-editor classification, and `board-validate` step specs (`Scrolls` `shared/workspace/`)
- Catalog, series, search, compose, and inference planes (`infra-data-pipelines`, `low-latency-service`, `infra-platform`)

## Map

| Area | Doc |
|------|-----|
| Folder layout, schema, ids, and current library contents | [architecture/personal-board-library.md](architecture/personal-board-library.md) |
| Linked-repo sync, import, last-editor validation, recovery | [operations/board-sync.md](operations/board-sync.md) |
| Sibling ownership around Scrolls | [Scrolls ecosystem](repo:scrolls/architecture/ecosystem.md) |
| Shared board JSON contract | [infra-platform contracts](repo:ifp/ecosystem/contracts.md) |

Root [README](../README.md) stays the short front door into this tree.
