---
type: comparison
tags: [itch, eobi, nasdaq, eurex, comparison]
sources: [raw/NQTVITCHSpecification.pdf, raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "ITCH 5.0 vs T7 EOBI 8.0.4"
updated: 2026-12-10
---

# Nasdaq TotalView-ITCH 5.0 vs Eurex/Xetra T7 EOBI 8.0

Both are full-depth, order-level, binary feeds. Details: [nasdaq-totalview-itch](nasdaq-totalview-itch.md), [eurex-t7-eobi](eurex-t7-eobi.md).

| Aspect | ITCH 5.0 | EOBI 8.0 |
|---|---|---|
| Asset classes | US equities (Nasdaq-run books; also carries order-level data for NYSE/Arca/BATS-listed names) | Selected benchmark derivatives + all cash products on T7 |
| Byte order | big-endian | little-endian |
| Message length | variable by type (not stated in spec; derivable) | fixed per `TemplateID`; `BodyLen` field in each message |
| Message identifier | 1-byte ASCII `Message Type` @0 | 2-byte `TemplateID` @2 (13xxx) after 2-byte `BodyLen` |
| Header | type, stock locate (2), tracking number (2), timestamp (6) = 11 bytes | `BodyLen`, `TemplateID`, `MsgSeqNum` (4) = 8 bytes; one 32-byte packet header per datagram |
| Instrument id | 2-byte *Stock Locate* (daily, from Stock Directory) plus 8-char symbol in many messages | 8-byte signed `SecurityID` (stable reference-data id, from T7 RDI/RDF) |
| Prices | 4-byte (8 for MWCB), 4 implied decimals | 8-byte signed, 8 implied decimals (negatives allowed) |
| Quantities | 4-byte shares (8 for cross shares / NOII) | 8-byte signed, 4 implied decimals (fractional quantities) |
| Timestamp | 6-byte ns since midnight per message | 8-byte ns since UNIX epoch UTC; several timestamps (gateway-in, matching-in, priority, transact) |
| Order key | day-unique `Order Reference Number` (8) | `(SecurityID, Side, TrdRegTSTimePriority)`; no order id; a priority-losing modify changes the key |
| Add | `A` / `F` (MPID) | Order Add 13100 |
| Reduce / remove | `X` partial cancel, `D` delete, `E`/`C` execute | Order Modify Same Priority 13106 (quantity reduce), Order Delete 13102, Partial/Full Order Execution 13105/13104 |
| Replace | `U` (new reference, side/stock unchanged) | Order Modify 13101 carries previous and new priority timestamps and prev price/qty |
| Execution | per-order `E`/`C` (cumulative), `P` trade for hidden, `Q` cross bulk print | execution summary (aggressor view) + per-passive-order executions with `TrdMatchID` per price level; hidden/synthetic matches only in summary |
| Executions on hidden liquidity | `P` Trade message (non-displayed) | `RestingHiddenQty` in Execution Summary; no individual message |
| Auctions | NOII (`I`) + Cross Trade (`Q`) | Auction BBO / Clearing Price; Trade Report for auction fills; Instrument State Change into/out of auction |
| Trade corrections | Broken Trade `B` | Trade Reversal 13200 (with updated statistics group) |
| Attribution | MPID on `F` | none |
| Statistics on incremental | derive from trades | derive; statistics sent on snapshot channel only |
| Recovery | via transport (SoupBinTCP/MoldUDP64 retransmit) and Glimpse (outside this spec) | built-in snapshot channel (out-of-band, same multicast style) + `LastMsgSeqNumProcessed` sync; Live-Live A/B feeds |
| Transport defined in spec | no (references SoupBinTCP, MoldUDP64) | yes (UDP multicast A/B, packet header, MTU 1372, sequence numbers) |
| Synthetic/implied pricing | n/a | derive from book; Execution Summary flags `ImpliedTrade`; implied-capable instruments in reference data |
| Session/state | System Event, Trading Action, Operational Halt, Reg SHO, MWCB | Product/Instrument State Change (+ mass), many auction and halt states |

Practical consequence: an ITCH book builder keys by order reference and mutates quantity; an EOBI book builder keys by priority timestamp and must re-key on Order Modify. See [order-book-reconstruction](order-book-reconstruction.md).
