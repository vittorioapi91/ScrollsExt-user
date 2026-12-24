---
id: scrollsext-user.operations.board-sync
title: Board sync
kind: operation
summary: How Scrolls links, hydrates, commits, imports, and validates boards stored in this user overlay repo.
status: active
covers:
  - boards/order.json
  - boards/untitled/untitled.json
contracts:
  - direction: inbound
    peer: Scrolls
    protocol: json
    interface: "GitHub App linked-repo sync, Import catalog, and last-editor board-validate dispatch"
  - direction: inbound
    peer: ScrollsExt
    protocol: json
    interface: "user import stays on the linked overlay; ScrollsExt defaults use a separate catalog path"
depends_on:
  - scrollsext-user.index
  - scrollsext-user.architecture.personal-board-library
  - scrolls.operations.local-dev
  - ifp.ecosystem.contracts
---

# Board sync

This repo has no runtime process. Keeping it healthy means keeping the GitHub tree readable by Scrolls Workspace: valid folder packages, a coherent `order.json`, and a `board-validate` workflow when a non-Scrolls actor edits a board.

## Link and hydrate

1. The user installs the Scrolls GitHub App and binds one board repo. Multi-repo installs prefer a `scrollsext-*` repository.
2. Scrolls hydrates My boards from the linked branch (default `main`) through the Contents API, then keeps an encrypted serve cache keyed by tip SHA.
3. Unlinked local boards merge onto the remote library on first link so linking does not wipe existing work.
4. After a successful linked write, Scrolls treats GitHub as source of truth and drops permanent local board ownership for that user.

Import listing for this overlay walks `boards/` directories on the linked repo. ScrollsExt defaults stay on the separate Defaults rail and do not appear in that user Import catalog.

## Saves from Scrolls

Create, save, generate, reorder, and copy-on-write commits go through the Scrolls GitHub App (`Scrolls Workspace Link`). Commit messages carry the `Scrolls-App: 1` trailer so last editor classifies as Scrolls.

A linked write replaces the `boards/` tree through the Git Data API:

- one folder per named board
- shell JSON with `widgets: []`
- one file per widget under `widgets/`
- `boards/order.json` rebuilt from library ids in display order

The current `untitled` package is a valid empty board: shell present, no widget files required.

## Import and last-editor gate

Welcome **Import** on a linked overlay lists each `boards/{handle}/` folder.

| Last editor of the board path | Scrolls behavior |
|-------------------------------|------------------|
| Scrolls App (`scrolls-workspace-link[bot]` or `Scrolls-App: 1`) | Bind into My boards. Skip validation. |
| User or any other actor | Dispatch `board-validate.yml` on **this** repo, attest the run, then show `/workspace/validation`. |

Validation checks folder layout, board JSON, widget JSON, and assemble (`widgets: []` on the shell, every `widgetFiles` basename present under `widgets/`, `schemaVersion` present). The workflow template lives in `ScrollsExt/.github/workflows/board-validate.yml` and is meant to be copied into user board repos.

This checkout currently has **no** `.github/workflows/board-validate.yml`. Import of a board whose last GitHub editor is not Scrolls will fail at dispatch until that workflow is present and the App has Actions permission.

## What this repo must keep true

- `boards/{handle}/{handle}.json` exists for every board folder.
- Shell `widgets` is `[]`. Referenced widget files exist.
- `library.handle` matches the folder name.
- `boards/order.json` `boardIds` are library ids. The live file lists `7d51dddf-36ea-4b52-96fb-96938c5c8fe8`, which matches `untitled`'s `library.id`.
- Hand edits on GitHub are allowed, but the next Import of that board requires validation.

## Recovery

| Symptom | Check | Repair |
|---------|-------|--------|
| Import catalog empty while linked | App install, bound owner/repo/branch, `boards/` folders | Re-bind the GitHub link; restore missing board folders from git history |
| Import asks for validation and dispatch fails | `.github/workflows/board-validate.yml` on the linked repo; App Actions permission | Copy the ScrollsExt workflow template onto `main` |
| Board opens with missing charts | `widgetFiles` vs `widgets/*.json` | Restore the missing widget file or remove the stale basename, then re-import |
| My boards order jumps after refresh | `boards/order.json` vs `library.id` values | Rewrite `boardIds` to the library ids in the intended order |
| Linked hydrate fails after a bad commit | Latest `main` JSON parse and folder layout | Revert the board folder to the last Scrolls App commit, or fix JSON and re-validate |

Do not repair a linked library by writing board blobs into Scrolls local disk as the durable home. GitHub remains the source of truth after link.

## Indexing

After board JSON changes land on `main`, refresh SpannerCG from infra-platform so `storage-infra/spannercg/graph.json` picks up new `boards/**/*.json` modules. Docs `covers:` entries must stay on those indexed paths.
