# F13 — Basic interactive graph and manual editing

Status: implemented and verified on 2026-12-09 (CI runs #18 and #19 passed the full foundation suite, including the new graph tests; merged through Unity PR #2). Code repository: `src/Unity.Api/Providers/GraphEndpoints.cs`, `web/src/explorer/` and ADR 0013.

## Scope delivered

- **Bounded graph read.** `GET /resources/{id}/graph?depth=1|2` returns `{rootId, depth, nodes, edges, truncated}` (Unity ADR 0027 later added `runtime`):
  - at most 50 nodes and 100 edges, with 200 stored edges examined per node;
  - a ten-second verification budget;
  - `no-store`, rate limited per user to 60 reads a minute.

  Every node passes the F10 discover, governance and native-visibility check. Every edge needs both endpoints, and traversal never goes through a hidden node. The root, the nodes and the edges are re-checked before the response, and nodes no longer reachable are dropped. `truncated` reflects only the visible graph, never hidden neighbours.
- **Relationship list.** The resource page lists visible relationships (direction, related resource, kind, cardinality, field mapping) with keyboard-accessible add, edit, check and delete. Delete asks for confirmation. Denied changes show "You can't change this relationship" without revealing why.
- **Add and edit dialog.** A modal dialog with catalog search for the target and a choice of direction, kind and cardinality. It also takes a description and an optional field pair. The resources of an existing relationship cannot change, matching F10.
- **Interactive graph.** React Flow, loaded only when a graph is opened. It supports pan and zoom, selection with a details panel, and an "Open in explorer" link. One-step neighbour expansion goes up to 150 merged nodes, with source and relationship-kind filters.

## Verification

- `tests/relationship-graph.mjs` uses a PostgreSQL ↔ MongoDB graph to check:
  - depth bounds and cross-provider traversal;
  - that MongoDB nodes, edges and their onward neighbours are absent for a PostgreSQL-only viewer, including through truncation;
  - concealed roots and outsiders;
  - grant and revocation taking effect on the next read;
  - denied create, edit and delete;
  - that deleting the only path drops the nodes behind it;
  - audit entries and the rate limit.
- `tests/e2e/graph.spec.ts` covers the member and viewer workflows:
  - a member adds a cross-provider resource-only link and a field-mapped foreign key, then edits, checks and deletes them, mostly from the keyboard;
  - the member opens, expands, filters and navigates the graph;
  - a viewer's delete is refused.

## Fix found along the way

Two quick preview-preference changes sent overlapping PATCH requests. The server answered 409 to one of them, and the client didn't retry, so a choice could be lost after a reload. Preference saves now run one at a time.

## Not covered

Native and composite foreign keys, value-based validation and a richer graph stay in E4. Identity-scoped graph filtering stays in E12. The fixtures are too small to exceed the node, edge and budget bounds, so truncation is covered by review rather than by a test.
