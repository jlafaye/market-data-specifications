---
type: concept
tags: [eurex, eobi, encoding, header]
sources: [raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "T7 Release 8.0 EOBI Manual v8.0.4"
updated: 2026-12-10
---

# EOBI datagram structure, headers and data types

Source: `raw/T7_EOBI_Manual_v.8.0.4.pdf` §7 (pp.28–34), §8.2 (pp.38–40). Protocol overview: [eurex-t7-eobi](eurex-t7-eobi.md).

## Datagram
Each UDP datagram = **Packet Header** (32 bytes) followed by one or more messages; a datagram holds updates for **one product only**. A datagram contains one *atomic unit of work* from the matching engine; if it does not fit in one datagram it is split: the first packet header has `CompletionIndicator = 0` (Incomplete) and the last has `1` (Complete). Repeating groups are never cut across datagrams.
Duplicate detection A/B: byte-compare the first 12 bytes of the datagram (header incl. `ApplSeqNum`); `BodyLen` and `TemplateID` are constant and `MsgSeqNum` is `0xFFFFFFFF` in the packet header (§4.16, p.22).

## Data types (Table 6, §7.4, p.34)
| Type | Encoding | "No value" |
|---|---|---|
| signed int | little endian, 1/2/4/8 bytes, MSB sign | `0x80`, `0x8000`, `0x80000000`, `0x8000000000000000` |
| unsigned int | little endian, 1/2/4/8 bytes | `0xFF`, `0xFFFF`, `0xFFFFFFFF`, `0xFFFFFFFFFFFFFFFF` |
| `PriceType` | integer with **8 implied decimals**; may be negative for some asset classes | as 8-byte signed |
| `QuantityType` | integer with **4 implied decimals** (8-byte signed since release 7.0) | as 8-byte signed |
| `Counter` | record/message counter | as 4-byte signed |
| `UTCTimestamp` | ns since UNIX epoch, UTC | as 8-byte unsigned |
| Fixed String | `PadN` fields: padding, "not used" | |

Field requirement column: `Y` required, `N` optional (may hold the "no value" pattern), `U` unused (padding).

## Packet Header (§8.2, p.38–39), TemplateID 13000, MsgType `U20` MarketDataReport, 32 bytes (derived: 24+8)
| Tag | Field | Req | Len | Off | Type | Notes |
|---|---|---|---|---|---|---|
| 9 | `BodyLen` | Y | 2 | 0 | unsigned | message bytes incl. this field |
| 28500 | `TemplateID` | Y | 2 | 2 | unsigned | 13000 |
| 34 | `MsgSeqNum` | U | 4 | 4 | unsigned | not used |
| 1181 | `ApplSeqNum` | Y | 4 | 8 | unsigned | contiguous, per channel (the table text says "incremented across products") |
| 1300 | `MarketSegmentID` | Y | 4 | 12 | signed | product identifier |
| 5948 | `PartitionID` | Y | 1 | 16 | unsigned | grouping of T7 products |
| 6228 | `CompletionIndicator` | Y | 1 | 17 | unsigned | 0 Incomplete, 1 Complete |
| 28841 | `ApplSeqResetIndicator` | Y | 1 | 18 | unsigned | 0 No reset, 1 Reset (set on first few incrementals after (re)start/fail-over) |
| 25020 | `Pad5` | U | 5 | 19 | | |
| 60 | `TransactTime` | Y | 8 | 24 | UTCTimestamp | when the feed handler wrote the packet to the wire (t9) |
Implied constants (not transmitted): `MsgType = U20`, `MDReportEvent = 0` (scope definition).

## Message Header (common to all messages after the packet header)
`BodyLen` @0 (2), `TemplateID` @2 (2), `MsgSeqNum` @4 (4) = 8 bytes; body starts at offset 8. In incremental messages `MsgSeqNum` is per product across message types; in snapshot messages it is per snapshot cycle (restarts at 0). `MsgSeqNum` is "Y" in all message types except Heartbeat, where it is "U".

## Implied constants
Each layout carries "implied message constants" that are *not* transmitted: `MsgType` (FIX 35), `MarketDataType` (28842), `MDUpdateAction` (279), `SecurityIDSource = M` (Marketplace). See [eobi-message-catalog](eobi-message-catalog.md).

## IP header classification (App. A.6, p.93)
EOBI marks packets using the IPv4 TOS field (RFC 2474 pool 2, local use): TOS `0x1C` Execution Summary; `0x2C` improved bid/ask spread; `0x3C` Execution Summary leading to improved spread; `0x4C` widened spread; `0x5C` Execution Summary leading to widened spread.
