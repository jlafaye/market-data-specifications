---
type: message
tags: [eurex, eobi, trades, executions, rfq]
sources: [raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "T7 Release 8.0 EOBI Manual v8.0.4"
updated: 2026-12-10
---

# EOBI trade data, request and heartbeat messages (§8.2–8.3, pp.40–50)

Offset convention and types as in [eobi-order-book-messages](eobi-order-book-messages.md). Enum values in [eobi-enums](eobi-enums.md).

## Execution Summary, 13202 (p.41), MarketDataType 12
Published first when an **incoming** order matched resting orders; individual executions follow ([eobi-order-book-messages](eobi-order-book-messages.md) Full/Partial Order Execution). Not sent for matches not triggered by an incoming order (e.g. spread books uncrossed after opening auction → synthetic matches).
| Tag | Field | Req | Len | Off | Type | Notes |
|---|---|---|---|---|---|---|
| 48 | `SecurityID` | Y | 8 | 8 | signed | initial instrument of the incoming order only |
| 2445 | `AggressorTime` | N | 8 | 16 | UTCTimestamp | matching-engine-in timestamp |
| 5979 | `RequestTime` | N | 8 | 24 | UTCTimestamp | gateway request-in |
| 17 | `ExecID` | Y | 8 | 32 | UTCTimestamp | matching timestamp |
| 32 | `LastQty` | Y | 8 | 40 | QuantityType | total quantity of the match |
| 2446 | `AggressorSide` | Y | 1 | 48 | unsigned | 1 triggered by buy, 2 by sell |
| 277 | `TradeCondition` | N | 2 | 50 | unsigned | 1 = Implied Trade |
| 31 | `LastPx` | Y | 8 | 56 | PriceType | **worst** price of the match |
| 28868 | `RestingHiddenQty` | N | 8 | 64 | QuantityType | hidden resting quantity included in `LastQty`; 0 if none; empty if ImpliedTrade |
| 28869 | `RestingCxlQty` | Y | 8 | 72 | QuantityType | quantity deleted by Self Match Prevention, not part of `LastQty` (may be 0) |
(`Pad1` @49, `Pad4` @52.) For derivatives it can drive fast trading decisions, but the execution messages must still be processed to be sure the book is correct.

## Trade Report, 13201 (p.46), MarketDataType 4
Auction trades, Volume Discovery (midpoint) executions, manually entered trades, reference prices, auction prices without turnover.
`TransactTime` @16, `LastQty` @24, `LastPx` @32, `TrdMatchID` @40 (N, 4 bytes; unset for reference price), `MatchType` (574) @44 (N), `MatchSubType` (28610) @45 (N), `AlgorithmicTradeIndicator` @46 (N, cash), `Pad1` @47, `TradeCondition` (277) @48 (N, 2 bytes), `Pad6` @50. `SecurityID` @8.
Special cases (§4.12, p.20): **reference price**: `LastQty = 0`, no `TrdMatchID`, no `MatchType`/`MatchSubType`; **auction price without turnover**: `LastQty = 0`, `MatchType = 7`, `MatchSubType` = 1/2/3 (opening/closing/intraday); **price without turnover in continuous auction**: `MatchType = 14`. A (auction) price without turnover counts as a regular price and updates last/high/low; reference prices do not affect statistics. Manual trades do not change high/low.
Xetra Midpoint (Volume Discovery) trades: `TradeCondition = 155` (§4.14); book trades and VDO trades have separate statistics in snapshots.

## Trade Reversal, 13200 (p.49), MarketDataType 3, MDUpdateAction 2 Delete
Reverses a previously published trade (only by Market Supervision, only for full quantity). `SecurityID` @8, `TransactTime` @16, `LastQty` @24, `LastPx` @32 (of the reversed trade), `TrdRegTSExecutionTime` (21001) @40 (N; matching timestamp of the new last trade), `TrdMatchID` @48 (Y), `TradeCondition` @52 (N; 153 Systematic Internalizer, 155 Midpoint), `Pad2` @54, `NoMDEntries` @56 (1), `Pad7` @57, then **MDTradeEntryGrp** (24 bytes per entry): `MDEntryPx` @+0 (N), `MDEntrySize` @+8 (N), `MDEntryType` @+16 (Y: 2 Trade, 4 Open, 5 Close, 7 High, 8 Low), `Pad7`. Carries changed statistics only. New traded volume is not reported: subtract the reversed quantity. Per the change log, "Exchange Last" and "Closing Price" may change on reversal.

## Quote Request, 13503 (p.43), MarketDataType 8
Requests market makers to quote. `SecurityID` @8, `LastQty` @16 (N, requested quantity), `Side` @24 (N), `Pad7` @25, `TransactTime` @32.

## Cross Request, 13502 (p.44), MarketDataType 7 (Cross Trade Announcement)
`SecurityID` @8, `LastPx` @16 (N; price for Liquidity Improvement Cross), `LastQty` @24 (N), `Side` @32 (N), `CrossRequestType` (28771) @33 (Y: 1 Cross Announcement, 2 Liquidity Improvement Cross), `InputSource` (979) @34 (N: 1 = CLIPClient Broker), `Pad5` @35, `TransactTime` @40.

## Heartbeat, 13001 (p.40), MsgType `0`
`LastMsgSeqNumProcessed` (369) @8 (Y, 4 bytes), `Pad4` @12. Sent per product at the configured interval when idle, from product state Start-Of-Day on; `0` until a message has been sent. Technical heartbeats use separate ports.

## Algorithmic Trade Indicator (§4.13, p.21)
Cash markets only. If a trading algorithm was involved in any matched order, all executions at that price level get `AlgorithmicTradeIndicator = 1`. In the manual's example (buy 3 @97.32 against 1@97.31, 1@97.32 human, 1@97.32 algo) the 97.31 execution is *not* flagged, the two 97.32 executions are. Auction trades flag the Trade Report likewise.

## Execution identifiers
`TrdMatchID` is unique per product per business day (a synthetic match can have several trade records with the same id). It maps to ETI `FillMatchID` (Execution Report), `QuoteEventMatchID` (Quote Execution Report) and `TrdMatchID` (Trade Capture Report). See [t7-timestamps](t7-timestamps.md).
