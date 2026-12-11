---
type: enum
tags: [eurex, eobi, enums]
sources: [raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "T7 Release 8.0 EOBI Manual v8.0.4"
updated: 2026-12-10
---

# EOBI enumerations (release 8.0)

Source: `raw/T7_EOBI_Manual_v.8.0.4.pdf` §8. FIX tag in parentheses.

- **Side (54)**: 1 Buy, 2 Sell. **AggressorSide (2446)**: 1 triggered by buy, 2 by sell. **OrdType (40)**: 1 Market Order (cash only).
- **TradingSessionID (336)**: 1 Day, 3 Morning, 5 Evening, 6 After Hours, 7 Holiday.
- **TradingSessionSubID (625)**: 1 Pre Trading, 3 Continuous, 4 Closing, 5 Post Trading, 7 Quiescent.
- **TradSesStatus (340)**: 1 Halted, 2 Open, 3 Closed.
- **MarketCondition (2705) / MassMarketCondition (28894)**: 0 Normal, 1 Stressed. **FastMarketIndicator (2447)**: 0 No, 1 Yes.
- **SecurityStatus (965) / SecurityMassStatus (30965)**: 1 Active, 2 Inactive, 4 Expired, 6 Knocked Out, 7 Knock Out Revoked, 9 Suspended, 11 Pending Deletion, 12 Knocked Out And Suspended (6/7/12: Continuous Auction Issuer cash only).
- **SecurityTradingStatus (326) / SecurityMassTradingStatus (1679)**: 2 Trading Halt, 200 Closed, 201 Restricted, 202 Book, 203 Continuous, 204 Opening Auction, 205 Opening Auction Freeze, 206 Intraday Auction, 207 Intraday Auction Freeze, 208 Circuit Breaker Auction, 209 Circuit Breaker Auction Freeze, 210 Closing Auction, 211 Closing Auction Freeze, 212 IPO Auction, 213 IPO Auction Freeze, 214 Pre Call, 215 Call, 216 Freeze. In Auction Clearing Price, tag 326 instead carries 7 Market Imbalance Buy / 8 Market Imbalance Sell.
- **SecurityTradingEvent (1174) / SecurityMassTradingEvent (1680)**: 10 Price volatility, auction extended; 11 extended again (cash only). **PotentialSecurityTradingEvent (28872)**: 0 None, 10 price volatility auction extended.
- **SoldOutIndicator (25155) / MassSoldOutIndicator (35155)**: 1 Sold Out (the "0 Not Sold Out" value was removed in 8.0).
- **InstrumentScopeProductComplex (1544) / ProductComplex (1227)**: 1 Simple Instrument, 2 Standard Option Strategy, 3 Non Standard Option Strategy, 4 Volatility Strategy, 5 Futures Spread, 6 Inter Product Spread, 7 Standard Futures Strategy, 8 Pack And Bundle, 9 Strip.
- **ImpliedMarketIndicator (1144)**: 0 Not Implied, 3 Implied In Out. **LegSecurityType (609)**: 1 multi-leg, 2 underlying leg. **LegSide (624)**: 1 Buy, 2 Sell.
- **MatchType (574)**: 3 Manual Trade Entry, 5 Trade from Uncrossing (derivatives only), 7 Trade from Auction (also APWT in cash and trades in continuous auction), 13 Trade from Liquidity Improvement Cross, 14 Price Without Turnover in Continuous Auction (cash only).
- **MatchSubType (28610)**: 1 Opening Auction, 2 Closing Auction, 3 Intraday Auction, 4 Circuit Breaker Auction, 5 IPO Auction (cash only). Not filled for uncrossing.
- **TradeCondition (277)** (Trade Report): 107 Out of sequence (only with MatchType 3 or 13), 153 Systematic Internalizer (AZ), 155 Midpoint price (BB; Volume Discovery Order), 156 Trading On Terms Of Issue (BC; cash only), 596 Special Auction (SA; Continuous Auction Specialist; for federal bonds, prices set with Bundesbank participation). Execution Summary: 1 Implied Trade. Trade Reversal: 153, 155. Instrument Summary entry: 153, 155.
- **MDEntryType (269)**: Trade Report/Reversal: 2 Trade, 4 Opening, 5 Closing, 7 High, 8 Low. Instrument Summary adds 66 Trade Volume, 101 Previous Closing Price, 200 Opening Auction, 201 Intraday Auction, 202 Circuit Breaker Auction, 203 Closing Auction, 204 IPO Auction.
- **CrossRequestType (28771)**: 1 Cross Announcement, 2 Liquidity Improvement Cross. **InputSource (979)**: 1 CLIPClient Broker.
- **AlgorithmicTradeIndicator (2667)**: 1 Algorithmic Trade (cash only).
- **CompletionIndicator (6228)**: 0 Incomplete, 1 Complete. **ApplSeqResetIndicator (28841)**: 0 No Reset, 1 Reset. **LastFragment (893)**: 0 N, 1 Y.
- **MDUpdateAction (279)** implied: 0 New, 1 Change, 2 Delete, 5 Overlay. **MarketDataType (28842)**: see [eobi-message-catalog](eobi-message-catalog.md) (1 Order Book Maintenance, 2 Order Book Execution, 3 Trade Reversal, 4 Trade Report, 5 Auction BBO, 6 Auction Clearing Price, 7 Cross Trade Announcement, 8 Quote Request, 9 Market Segment Snapshot, 10 Single Instrument Snapshot, 11 Order Book Snapshot, 12 Match Event, 13 Top Of Book).

Source quirks: the change log cites `TradeCondition` as tag 326 (it is 277, tag 326 is `SecurityTradingStatus`). In the Trade Report layout the prose describes only 107, 155, 156 and 596, but the value table also lists 153 Systematic Internalizer. The Trade Report introduction says the reason for a trade is given by the combination of `MatchType`, `MatchSubType` and `TradeCondition`.
