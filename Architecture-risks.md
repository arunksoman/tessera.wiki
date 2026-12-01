# Architecture risks

A review of the architecture from December 2026, at commit `4177626`. The overall design holds and needs no redesign. These are the places where it trusts a guess or a promise instead of checking it, or where a decision is still open. Nothing here is scheduled unless an issue is named.

| # | Risk | Decide before | Issue |
|---|---|---|---|
| 1 | Transaction state is inferred from text | v0.8 contract work | [#102](https://github.com/arunksoman/tessera/issues/102), partly |
| 2 | The conformance suite has gaps | v0.6.1 | None |
| 3 | No outside plugin proves the contract | Contract freeze, [#79](https://github.com/arunksoman/tessera/issues/79) | None |
| 4 | Optional interfaces multiply | v0.8 contract work | None |
| 5 | JSON is slow for wide results | v0.7 | [#66](https://github.com/arunksoman/tessera/issues/66) |
| 6 | Safety calls cross the process boundary | Contract freeze, [#79](https://github.com/arunksoman/tessera/issues/79) | None |
| 7 | Local state assumes one process | v0.6.3 | [#112](https://github.com/arunksoman/tessera/issues/112), [#113](https://github.com/arunksoman/tessera/issues/113), partly |
| 8 | `tess serve` is not a multi-user server | v0.10 | [#82](https://github.com/arunksoman/tessera/issues/82) for multi-user |
| 9 | Web and TUI duplicate work | v1.0 | None |
| 10 | Breadth comes before daily use | v0.9 | [#134](https://github.com/arunksoman/tessera/issues/134) |
| 11 | design.md mixes built and planned | Any time | None |

## 1. Transaction state is inferred from text

`Classification.Tx` works out the state from statement words, but only the server knows it. Tested cases where it is wrong: a MySQL deadlock, a failed PostgreSQL `COMMIT`, and `BEGIN ISOLATION LEVEL SERIALIZABLE`. MongoDB transactions are API calls, so text never shows them.

**Proposal:** classification may ask for confirmation, but is never the source of truth. Design #102 and the `Transactor` facet from [contract-review.md](https://github.com/arunksoman/tessera/blob/main/design-spec/contract-review.md) as one interface, or it will be built twice.

## 2. The conformance suite has gaps

Every tile runs `tiletest`, yet it missed session leaks, floating-point edits, binary round trips, and collation in edit guards. The plugin testing page lists `SessionState` as proving that session state does not leak, but the test covers only read-only mode.

**Proposal:** treat `tiletest` as part of the v1 contract. Each v0.6.x bug that any tile could have adds its case there first.

## 3. No outside plugin proves the contract

The DuckDB plugin imports `internal/lang/sqlish` and `internal/tiles/sqlgen`, which Go forbids outside this repository. A third-party SQL plugin must rewrite the lexer, the classifier, and guarded edits, which are the safety-critical parts. ClickHouse, if built the same way, would not change this.

**Decision needed:** publish a small SQL helper package, or state that SQL plugins are first-party only. Publishing is the better choice for an open plugin system, at the cost of a second API to keep stable.

## 4. Optional interfaces multiply

The plugin client builds a struct for each combination of facets. Four connection facets need 16 cases in `wrapConn`, and three more would need 128.

**Proposal:** follow `Fetcher`. Its methods are always present on the host side, and a plugin without it answers "not supported". Use that for every new facet on the wire.

## 5. JSON is slow for wide results

JSON lines suit calls, but the protocol tops out at about 517k one-column rows per second. Wide results have not been measured.

**Proposal:** keep JSON for calls, and add one binary frame for `Batch` only if the wide measurement in #66 calls for it.

## 6. Safety calls cross the process boundary

`Split`, `Classify`, and `Redact` are remote calls for plugins, so each statement costs several round trips, and a slow plugin slows the gate. A plugin also judges its own statements. The host fails safe when it cannot answer.

**Proposal:** accept it, since plugins are trusted code, and say so in the security docs.

## 7. Local state assumes one process

Config, the vault, and the audit log were built for one process, but the CLI, the TUI, and `tess serve` run together. The audit entry is also written after the statement runs, so a crash between the two leaves a gap.

**Proposal:** write down that many processes always share the config directory. #112 and #113 fix the races.

**Decision needed:** if audit is a security control, record the intent before the statement runs. If it is a log, document the gap.

## 8. tess serve is not a multi-user server

In-memory sessions, consoles pinned to connections, one lock in the connection manager, and state on disk all fit one person. [#121](https://github.com/arunksoman/tessera/issues/121) removes the lock.

**Proposal:** keep the limit of one administrator and one replica. Multi-user needs separate credentials and state for each user, which is a redesign. The Helm chart must not pull it forward.

## 9. Web and TUI duplicate work

Every feature costs twice, and the two already differ. The web app lacks history, completion from the database, and a warning before work is lost. The TUI lacks export and the table designer. `task.md` promises both.

**Decision needed:** make the web app the full front-end and the TUI the fast subset, and list what the TUI will not get.

## 10. Breadth comes before daily use

The roadmap adds three database families before a user can insert or delete a row without SQL.

**Proposal:** move #134 ahead of v0.9. It needs [#128](https://github.com/arunksoman/tessera/issues/128) from v0.8.

## 11. design.md mixes built and planned

It still describes Wails, Redis, and multi-user beside what exists.

**Proposal:** split it into what is and what may be.

## Suggested order

1. Real session state, as one interface for SQL and MongoDB (1)
2. `tiletest` first for v0.6.x bugs (2)
3. The decision on SQL helpers (3)
4. Row insert and delete before Elasticsearch (10)

## What this review did not cover

It is based on code, design documents, and tests of specific bugs. It did not use user feedback, and wide results were not measured.
