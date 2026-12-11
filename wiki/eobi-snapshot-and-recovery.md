---
type: concept
tags: [eurex, eobi, snapshot, recovery, sequencing]
sources: [raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "T7 Release 8.0 EOBI Manual v8.0.4"
updated: 2026-12-10
---

# EOBI snapshot channel, recovery and availability

Source: `raw/T7_EOBI_Manual_v.8.0.4.pdf` §4.1, §4.15–4.16, §6, §7.3, §8.7, A.5. Protocol: [eurex-t7-eobi](eurex-t7-eobi.md).

## Snapshot cycle (§7.3, pp.31–33)
- Snapshot channels are sent periodically between product states Start-Of-Day and Post-End-Of-Day; they stop once all products reach Post-End-Of-Day.
- Cycle contents per product: **Product Summary** (13600) once → for each instrument: **Instrument Summary** (13601, trade statistics, state, `TotNoOrders`) → all visible **Snapshot Orders** (13602) of that instrument. During auctions the orders are replaced by Auction BBO or Auction Clearing Price.
- Sequencing in a cycle: `ApplSeqNum` contiguous across products; `MsgSeqNum` of the first message of a new cycle is **0** and increments across *all messages and products* in the cycle; `CompletionIndicator = 1` on the last datagram of each product's snapshot (product boundary; messages within are self-contained).
- Order sending sequence: product id ascending, instrument id ascending; then per price level best to worst, alternating bid/offer **"zig-zag"** (both sides at a level before the next level; within a side oldest first). Example from the manual: B1, S1, B2, B3, S2, S3, S4, B4, S5, B5, B6.
- Snapshots also cover intraday-created complex instruments, even with no activity. Top Of Book is published from post-trading to end-of-day.
- Not on snapshots: Cross/Quote Requests, intraday-created complex instrument definitions, manually entered trades (§4.1).

## Product Summary, 13600 (p.82), 24 bytes
`LastMsgSeqNumProcessed` (369) @8 (Y): last incremental message sequence number for the product; synchronization link. `TradingSessionID` @12, `TradingSessionSubID` @13, `TradSesStatus` @14 (all N since 7.1), `MarketCondition` @15 (N), `FastMarketIndicator` @16 (Y), `Pad7` @17. MarketDataType 9.

## Instrument Summary, 13601 (p.84), 48 bytes + 24 per entry
`SecurityID` @8, `LastUpdateTime` (779) @16 (Y; last update of the book), `TrdRegTSExecutionTime` @24 (N), `TotNoOrders` (68) @32 (Y, 2-byte Counter; number of orders to follow), `SecurityStatus` @34, `SecurityTradingStatus` @35, `MarketCondition` @36, `FastMarketIndicator` @37, `SecurityTradingEvent` @38 (N), `SoldOutIndicator` @39 (N), `NoMDEntries` @40 (Y), `Pad7` @41; **MDInstrumentEntryGrp** from @48, 24 bytes each: `MDEntryPx` @+0 (N), `MDEntrySize` @+8 (N), `MDEntryType` @+16 (Y: 2 Trade, 4 Open, 5 Close, 7 High, 8 Low, 66 Trade Volume, 101 Previous Closing Price, 200 Opening Auction, 201 Intraday Auction, 202 Circuit Breaker Auction, 203 Closing Auction, 204 IPO Auction), `Pad1` @+17, `TradeCondition` @+18 (N; 153 or 155, with types 2/66), `Pad4` @+20. MarketDataType 10. The statistics group is never truncated.

## Initial build / recovery (§4.1, §4.16, pp.13–15, 22–23)
1. Subscribe to the **incremental** channel and buffer; subscribe to the **snapshot** channel of the product.
2. Wait for a full product snapshot (Product Summary through `CompletionIndicator = 1`).
3. Build the book; then apply buffered incremental messages with `MsgSeqNum` > `LastMsgSeqNumProcessed` from the Product Summary.
- Recover **per product** (all instruments): `LastMsgSeqNumProcessed` is product-level and synthetic prices must be re-derived from all books.
- **Live-Live**: process both services A and B; drop duplicates by `ApplSeqNum`; if a packet is lost on both, use the snapshot.
- **Exchange fail-over** of the incremental channel: `ApplSeqNum` resets to 1 while `MsgSeqNum` keeps increasing; on seeing an unexpected (lower or equal) `ApplSeqNum` resubscribe to the snapshot. Packets from the old sender are expected to have `TransactTime` < t0 of the new sender; out-of-order arrival is possible during the fail-over period.
- **Full restart**: `ApplSeqNum` and `MsgSeqNum` both reset to 1; `ApplSeqResetIndicator = 1` on the first few incremental packets after (re)start; wait for the first message after the restart (restart takes longer than the heartbeat interval).
- **Heartbeats** let consumers detect gaps for quiet products.

## Availability by product state (Table 4, pp.26–27; "guideline, not deterministic")
| Product state | Typical messages |
|---|---|
| Start-Of-Day | Product/Instrument State Change, Add Complex Instrument, Product & Instrument Summary, Heartbeat |
| Pre-Trading | + Order Mass Delete, Trade Report (manual), Trade Reversal, Top Of Book (Continuous Auction only) |
| Trading | state changes, Add Complex Instrument, Order Add/Modify/Modify Same Priority/Delete, Partial/Full Execution, Execution Summary, Auction BBO / Clearing Price (during auction), Cross Request, Quote Request, Heartbeat, snapshot messages (Product/Instrument Summary, Snapshot Order), Trade Report/Reversal, Top Of Book (Continuous Auction only) |
| Closing | state changes, Auction BBO / Clearing Price, summaries, Trade Report, Heartbeat, Trade Reversal |
| Post-Trading | state changes, Order Mass Delete, summaries, Trade Report, Top Of Book, Trade Reversal, Heartbeat |
| End-Of-Day | state changes, summaries, Top Of Book, Heartbeat |
| Post-End-Of-Day | none |
| Halt | state changes, Order Mass Delete, summaries |
| Holiday | state changes, summaries, Heartbeat |

## Reference data needed (App. A.5, p.92)
From T7 RDI/RDF: `MDBookType` (1021) = 3 (Order Depth); `MDFeedType` (1022) = `HI` (high-bandwidth incrementals) or `HS` (high-bandwidth snapshots); primary multicast address in `PrimaryServiceLocationID` (2567) with port `PrimaryServiceLocationSubID` (28591); secondary address `SecondaryServiceLocationID` (2568), port `SecondaryServiceLocationSubID` (28593). RDF is FIXML, compressed, refreshed about every 5 minutes via the Common Report Engine. Multicast addresses/ports do not change during trading hours; the full address list is in the separate "Exchange and Settlement Network Access" document (not in this source).
