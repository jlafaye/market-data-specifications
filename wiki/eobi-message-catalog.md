---
type: message
tags: [eurex, eobi, catalog, template-id]
sources: [raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "T7 Release 8.0 EOBI Manual v8.0.4"
updated: 2026-12-10
---

# EOBI message catalog (release 8.0)

Template IDs: Table 2 (§4, p.13), Table 5 (§7.2, p.30), §8.1 (pp.36–37). **Fixed size** = derived by me from last field offset + length (the manual gives `BodyLen` per message at runtime but no size table); for messages with repeating groups: base + n × group size.

| Message | TemplateID | FIX MsgType (35) | MarketDataType (28842) | Size (derived) | Channel | Detail |
|---|---|---|---|---|---|---|
| Packet Header | 13000 | `U20` MarketDataReport | n/a | 32 | both | [eobi-datagram-and-data-types](eobi-datagram-and-data-types.md) |
| Heartbeat | 13001 | `0` | n/a | 16 | incremental | [eobi-snapshot-and-recovery](eobi-snapshot-and-recovery.md) |
| Order Add | 13100 | `U21` MarketDataOrder | 1 Order Book Maintenance, action 0 New | 56 | incr | [eobi-order-book-messages](eobi-order-book-messages.md) |
| Order Modify | 13101 | `U21` | 1, action 1 Change | 80 | incr | same |
| Order Delete | 13102 | `U21` | 1, action 2 Delete | 64 | incr | same |
| Order Mass Delete | 13103 | `U21` | 1, action 2 Delete | 24 | incr | same |
| Full Order Execution | 13104 | `U21` | 2 Order Book Execution, action 1 Change | 56 | incr | same |
| Partial Order Execution | 13105 | `U21` | 2, action 1 | 56 | incr | same |
| Order Modify Same Priority | 13106 | `U21` | 1, action 1 | 72 | incr | same |
| Trade Reversal | 13200 | `U22` MarketDataTrade | 3 Trade Reversal, action 2 Delete | 64 + 24n | incr | [eobi-trade-and-request-messages](eobi-trade-and-request-messages.md) |
| Trade Report | 13201 | `U22` | 4 Trade Report, action 0 New | 56 | incr | same |
| Execution Summary | 13202 | `U22` | 12 Match Event, action 0 New | 80 | incr | same |
| Product State Change | 13300 | `h` TradingSessionStatus | n/a (TradSesEvent 3 = Status Change) | 24 | incr+snapshot state | [eobi-state-and-reference-messages](eobi-state-and-reference-messages.md) |
| Instrument State Change | 13301 | `f` SecurityStatus | n/a | 32 | incr | same |
| Mass Instrument State Change | 13302 | `CO` SecurityMassStatus | n/a | 32 + 16n | incr | same |
| Add Complex Instrument | 13400 | `BP` SecurityDefinitionUpdateReport | n/a (SecurityType `MLEG`, SecurityUpdateAction `A`) | 32 + 32n legs | incr | same |
| Auction Best Bid/Offer | 13500 | `U23` MarketDataInstrument | 5 Auction BBO | 64 | incr (and snapshot during auction) | [eobi-order-book-messages](eobi-order-book-messages.md) |
| Auction Clearing Price | 13501 | `U23` | 6 Auction Clearing Price | 56 | incr | same |
| Cross Request | 13502 | `U23` | 7 Cross Trade Announcement | 48 | incr only | [eobi-trade-and-request-messages](eobi-trade-and-request-messages.md) |
| Quote Request | 13503 | `U23` | 8 Quote Request | 40 | incr only | same |
| Top Of Book | 13504 | `U23` | 13 Top Of Book | 56 | incr + snapshot | [eobi-order-book-messages](eobi-order-book-messages.md) |
| Product Summary | 13600 | `U23` | 9 Market Segment Snapshot | 24 | snapshot | [eobi-snapshot-and-recovery](eobi-snapshot-and-recovery.md) |
| Instrument Summary | 13601 | `U23` | 10 Single Instrument Snapshot | 48 + 24n | snapshot | same |
| Snapshot Order | 13602 | `U21` | 11 Order Book Snapshot, action 5 Overlay | 40 | snapshot | same |

Sub-headings used in §8.1: General (Packet Header, Heartbeat); Trade Data; Order Data (Top of Book is listed here); State Change; Reference Data; Snapshot.

Notes
- Messages on the incremental channel: Table 5 (p.30), 19 types; snapshot channel carries Product Summary, Instrument Summary, Snapshot Order plus Auction BBO / Auction Clearing Price / Top of Book / state messages as described in §4.1, §4.8 and §7.3.
- Messages **not** on snapshot: Cross Request, Quote Request, intraday-created complex instrument definitions, manually entered trades (§4.1, p.15).
- No fixed ordering of incremental messages is defined; identify by `TemplateID` (§7.2).
- Message availability by product state: [eobi-snapshot-and-recovery](eobi-snapshot-and-recovery.md).
