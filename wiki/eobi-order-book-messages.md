---
type: message
tags: [eurex, eobi, orders, auction]
sources: [raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "T7 Release 8.0 EOBI Manual v8.0.4"
updated: 2026-12-10
---

# EOBI order book messages (§8.4, pp.51–68)

Offsets are from the start of the message (message header `BodyLen`@0, `TemplateID`@2, `MsgSeqNum`@4; body from @8). Types: `PriceType` = 8-byte, 8 decimals; `QuantityType` = 8-byte, 4 decimals; timestamps 8-byte ns since epoch UTC. `Req`: Y required / N optional. See [eobi-datagram-and-data-types](eobi-datagram-and-data-types.md), enums in [eobi-enums](eobi-enums.md).

Order key: `(SecurityID, Side, TrdRegTSTimePriority)`.

## Order Add, 13100 (p.51)
| Tag | Field | Req | Len | Off | Type |
|---|---|---|---|---|---|
| 21002 | `TrdRegTSTimeIn` (gateway-in) | N | 8 | 8 | UTCTimestamp |
| 48 | `SecurityID` | Y | 8 | 16 | signed |
| 21008 | `TrdRegTSTimePriority` | Y | 8 | 24 | UTCTimestamp |
| 1138 | `DisplayQty` | Y | 8 | 32 | QuantityType |
| 54 | `Side` (1 Buy, 2 Sell) | Y | 1 | 40 | unsigned |
| 40 | `OrdType` (1 Market; cash only) | N | 1 | 41 | unsigned |
| 25021 | `Pad6` | U | 6 | 42 | |
| 44 | `Price` | N | 8 | 48 | PriceType |
Sent each time a visible order is added. If an incoming order fully matches it produces no Add; a partially matched one is added *after* its executions. `TrdRegTSTimeIn` is not set for self-triggered transactions (e.g. state change opening the book).

## Order Modify, 13101 (p.54)
Changes priority (price change, quantity increase, change of non-visible attribute such as an OCO stop price).
`TrdRegTSTimeIn` @8 (Y), `TrdRegTSPrevTimePriority` (21026) @16 (Y), `PrevPrice` (28855) @24 (N), `PrevDisplayQty` (28867) @32 (Y), `SecurityID` @40, new `TrdRegTSTimePriority` @48, `DisplayQty` @56, `Side` @64, `OrdType` @65, `Pad6` @66, `Price` @72. The old key is `(SecurityID, Side, TrdRegTSPrevTimePriority)`; the new key uses the new priority timestamp. If only a non-visible attribute changed, `PrevPrice`/`PrevDisplayQty` equal the current values.

## Order Modify Same Priority, 13106 (p.56)
Priority kept (e.g. quantity reduced). `TrdRegTSTimeIn` @8 (Y), `TransactTime` @16 (Y), `PrevDisplayQty` @24 (Y), `SecurityID` @32, `TrdRegTSTimePriority` @40 (identical to the original), `DisplayQty` @48, `Side` @56, `OrdType` @57, `Pad6` @58, `Price` @64.

## Order Delete, 13102 (p.58)
`TrdRegTSTimeIn` @8 (N; not set for self-triggered deletes such as instrument expiry), `TransactTime` @16, `SecurityID` @24, `TrdRegTSTimePriority` @32, `DisplayQty` @40 (former quantity), `Side` @48, `OrdType` @49, `Pad6` @50, `Price` @56 (former price).

## Order Mass Delete, 13103 (p.60)
`SecurityID` @8, `TransactTime` @16. Whole book of the instrument is emptied (e.g. in Pre-Trading, Post-Trading, Halt states).

## Partial Order Execution, 13105 (p.61) / Full Order Execution, 13104 (p.63)
Identical layouts. Passive visible order executed at its displayed price (or uncrossed). Remaining quantity of a partial = book quantity − `LastQty`; a full execution means delete the order.
`Side` @8, `OrdType` @9, `AlgorithmicTradeIndicator` (2667) @10 (N; 1 = algorithmic; cash only), `Pad1` @11, `TrdMatchID` (880) @12 (Y, 4 bytes unsigned), `Price` @16 (N; price at which the order entered the book), `TrdRegTSTimePriority` @24, `SecurityID` @32, `LastQty` @40, `LastPx` @48 (matching price). `Price` equals `LastPx` except during auction uncrossing/synthetic matching. These messages are not sent for matches against non-visible orders (market orders, synthetic matches); the Execution Summary then carries the facts.

## Auction Best Bid/Offer, 13500 (p.65)
Uncrossed book during an auction. `TransactTime` @8, `SecurityID` @16, `BidPx` @24 (N), `OfferPx` @32 (N), `BidSize` @40 and `OfferSize` @48 (cash only), `PotentialSecurityTradingEvent` (28872) @56 (N; 0 None), `BidOrdType` (28784) @57 and `OfferOrdType` (28785) @58 (1 = market orders exist on that side if price not set), `Pad5` @59. On the snapshot channel a message is present even for an empty book.

## Auction Clearing Price, 13501 (p.67)
Crossed book during an auction (mutually exclusive with Auction BBO). `TransactTime` @8, `SecurityID` @16, `LastPx` @24 (indicative auction price), `LastQty` @32 (N, cash only), `ImbalanceQty` (28893) @40 (N, cash only), `SecurityTradingStatus` (326) @48 (N; 7 Market Imbalance Buy, 8 Market Imbalance Sell), `PotentialSecurityTradingEvent` @49 (N; 0 None, 10 price volatility auction extended), `Pad6` @50.
No explicit message clears earlier BBO/clearing prices; when continuous trading starts the full book is published ("zig-zag").

## Top Of Book, 13504 (p.53)
BBO per instrument, published (incremental and snapshot) from post-trading until end-of-day, and for Continuous Auction products also in pre-trading/trading. `TransactTime` @8, `SecurityID` @16, `BidPx` @24, `OfferPx` @32, `BidSize` @40, `OfferSize` @48 (all N).

## Snapshot Order, 13602 (p.88)
See [eobi-snapshot-and-recovery](eobi-snapshot-and-recovery.md). `TrdRegTSTimePriority` @8, `DisplayQty` @16, `Side` @24, `OrdType` @25, `Pad6` @26, `Price` @32; action 5 = Overlay.

## Behaviour notes
- During auctions, derivatives books publish no depth/quantity; cash books may show quantities or even an open book depending on `ClosedBookIndicator` (28874) / `MarketImbalanceIndicator` (28875) in reference data (§4.8).
- Trade statistics only via snapshots; derive them from executions otherwise (§4.7).
- Order book reconstruction logic: [order-book-reconstruction](order-book-reconstruction.md).
