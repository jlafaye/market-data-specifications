---
type: protocol
tags: [eurex, xetra, deutsche-boerse, t7, eobi, order-level, binary, multicast]
sources: [raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "T7 Release 8.0 EOBI Manual v8.0.4 (build 80.5.35.ga-80005030-42), dated 2020-03-02"
updated: 2026-12-10
---

# Eurex / Xetra T7 Enhanced Order Book Interface (EOBI)

Deutsche Börse Group's full-depth, un-netted, order-level market data interface for the **T7** trading system. Covers a selected group of benchmark **derivatives** products and **all cash market** products (product scope listed in T7 RDI/RDF reference data, App. A.1). Alternative to T7 EMDI/MDI for low-latency, high-bandwidth recipients. Source: `raw/T7_EOBI_Manual_v.8.0.4.pdf` (97 pages; page numbers below are the manual's own).

> Version warning: this is release 8.0 (manual dated 2020-03-02). Later T7 releases exist and "T7 EOBI does not offer any layout-level backward compatibility between two releases" (§2, p.7); do not assume these layouts apply to current production.

## Characteristics (§3, pp.9–10)
- Publishes each visible order and quote side with instrument id, side, price, priority timestamp, quantity; executions; product/instrument states; intraday complex instruments; Request for Quotes; Cross announcements; manual trades and trade reversals.
- **Not** provided explicitly (derive yourself): price levels/aggregation, synthetic (implied) prices, fully-matched incoming visible orders (only visible via executions), trade statistics on the incremental channel (statistics only on snapshots).
- **Fixed-length binary** messages, **little-endian**, padded for alignment, no compression. Follows FIX 5.0 SP2 semantics (FIX tag numbers cited per field).
- Transport: UDP multicast, **"Live-Live"** dual feeds (**Service A / Service B**, identical content), **out-of-band** snapshot channel separate from the incremental channel. MTU max **1372 bytes** per transmission unit.
- Even partitions publish on Service A first then B; odd partitions B then A (by `PartitionID`).
- Unlike T7 EMDI/MDI/RDI: no `SenderCompID`; packet sequence numbers increment per channel only; `MarketSegmentID` only in the packet header.
- Reference data (multicast addresses, ports, book type) comes from T7 RDI / T7 RDF; see [eobi-snapshot-and-recovery](eobi-snapshot-and-recovery.md).

## Sequencing
- **Packet sequence** `ApplSeqNum` (packet header): contiguous per EOBI channel (service A and B identical numbering), used to detect duplicates and gaps.
- **Message sequence** `MsgSeqNum` (message header): contiguous **per product** across message types on the incremental feed; on snapshot feed incremented per snapshot cycle (§4, §7.1).
- `templateID` in each message header identifies the layout and determines the fixed message size.

## Document map
- Header/datagram/data types: [eobi-datagram-and-data-types](eobi-datagram-and-data-types.md)
- Template IDs and message index: [eobi-message-catalog](eobi-message-catalog.md)
- Order book messages: [eobi-order-book-messages](eobi-order-book-messages.md)
- Trades, executions, requests: [eobi-trade-and-request-messages](eobi-trade-and-request-messages.md)
- State and reference messages: [eobi-state-and-reference-messages](eobi-state-and-reference-messages.md)
- Snapshot cycle, recovery, availability by product state: [eobi-snapshot-and-recovery](eobi-snapshot-and-recovery.md)
- Enumerations: [eobi-enums](eobi-enums.md)
- Timestamps: [t7-timestamps](t7-timestamps.md)
- Versus Nasdaq ITCH: [itch-vs-eobi-comparison](itch-vs-eobi-comparison.md)

## Visibility of orders (Table 1, §4, p.11)
Visible in book: regular limit orders, quotes, triggered stop-limit orders, OCO, GFD/GTC/GTD regular orders; market orders (cash products only). Not visible: triggered closing-auction-only orders, untriggered stop market/limit, IOC limit orders, rejected orders.

## Order identity
An order is keyed by **(SecurityID, Side, TrdRegTSTimePriority)**. A modification that loses priority yields a new `TrdRegTSTimePriority`; the old one is in `TrdRegTSPrevTimePriority` (see [eobi-order-book-messages](eobi-order-book-messages.md)). Linking public and private (ETI) data: [t7-timestamps](t7-timestamps.md).

## Change log (App. B, pp.94–96) key points for 8.0
Packet header TemplateID is 13000 (was 13004 in 7.0, 13005 in 7.1); Mass Instrument State Change (MsgType `CO`) introduced; valid value 216 Freeze added to SecurityTradingStatus; Top Of Book added to Pre-Trading and Trading states for Continuous Auction products; Xetra BEST and Systematic Internalizer references removed; `TradeCondition` value 156 renamed "Trading On Terms Of Issue (BC)"; `596 = Special Auction (SA)` replaced `86 = Final Price of Session (V)`; Appendix A.6 (IP TOS classification) added. 7.0 changed all quantities to `QuantityType` (8-byte signed, 4 decimals).
