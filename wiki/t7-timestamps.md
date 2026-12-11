---
type: concept
tags: [eurex, eobi, timestamps, latency, eti]
sources: [raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "T7 Release 8.0 EOBI Manual v8.0.4"
updated: 2026-12-10
---

# T7 timestamps and linking EOBI with ETI

Source: `raw/T7_EOBI_Manual_v.8.0.4.pdf` §5 (pp.24–25), App. A.3 (pp.90–91). All T7 timestamps are **UTC, ns since the UNIX epoch**.

| Point | Semantic | FIX fields | Description |
|---|---|---|---|
| t3n | gateway request in | `RequestTime` (5979), `TrdRegTSTimeIn` (21002) | taken when the first bit of a request arrives on the PS gateway NIC (if available) |
| t3 | gateway request in (fallback) | same | read from the socket on the participant side of the gateway (if t3n unavailable) |
| t5 | matching engine in | `AggressorTime` (2445) | when the matching engine reads the request |
| t7 | priority / creation / transaction timestamp | `TrdRegTSTimePriority` (21008), `ExecID` (17), `TransactTime` (60) | when the transaction is functionally processed; unique per product |
| t8 | T7 EMDI out | `SendingTime` | datagram put on the wire (EMDI) |
| t9 | T7 EOBI out | `TransactTime` (60) in the packet header | datagram put on the wire (EOBI) |

Release 8.0 change: "Matching Engine-In timestamp" wording referring to `TrdRegTSTimeIn` was changed to **Gateway-In** throughout. Aggressor timestamp, when set, equals the matching-engine-in timestamp.

## EOBI ↔ ETI field mapping (Table 8, p.90)
| Meaning | EOBI (public) | ETI (private) |
|---|---|---|
| Security id | `SecurityID` | `SecurityID` |
| Order priority timestamp | `TrdRegTSTimePriority` | `TrdRegTSTimePriority` / `ExecID` (standard orders); `ExecID` (lean orders) |
| Matching engine-in | `AggressorTime` | `TrdRegTSTimeIn` |
| Gateway-in | `TrdRegTSTimeIn` | `RequestTime` |
| Match step id | `TrdMatchID` | `FillMatchID`, `QuoteEventMatchID`, `TrdMatchID` |

A modified order loses priority (new priority timestamp) if its price, quantity (increase) or order type changes; for quotes `QuoteResponseID` in `MassQuoteResponse` carries the priority timestamp of the quote side and `MassActionReportID` in `QuoteActivationResponse` the transaction timestamp. If priority is unchanged, ETI provides no `ExecID`.
A match across several price levels is one *matching event* with several *match steps*; each has a `TrdMatchID` unique per product per business day.

Related: [eurex-t7-eobi](eurex-t7-eobi.md), [itch-vs-eobi-comparison](itch-vs-eobi-comparison.md).
