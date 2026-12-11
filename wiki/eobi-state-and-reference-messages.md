---
type: message
tags: [eurex, eobi, state, reference-data]
sources: [raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "T7 Release 8.0 EOBI Manual v8.0.4"
updated: 2026-12-10
---

# EOBI state change and reference messages (§8.5–8.6, pp.69–81)

Conventions: [eobi-order-book-messages](eobi-order-book-messages.md); enums [eobi-enums](eobi-enums.md). Concepts (§4.9): the product state is in `TradingSessionSubID`; for **quiescent** sub-states also evaluate `TradingSessionID`; a halt is flagged by `TradSesStatus = 1`; fast market by `FastMarketIndicator`. Instrument state is `SecurityTradingStatus`; instrument *status* (active/suspended/inactive) is `SecurityStatus`. `ProductStateChange` is **not** published for IPS (inter-product spread) products; their instrument state comes via Instrument State Change (and `TradingSessionID`/`SubID` are then unset in Product Summary).

## Product State Change, 13300 (p.69), MsgType `h`
`TradingSessionID` (336) @8 (Y), `TradingSessionSubID` (625) @9 (Y), `TradSesStatus` (340) @10 (Y), `MarketCondition` (2705) @11 (N: 0 Normal, 1 Stressed), `FastMarketIndicator` (2447) @12 (Y), `Pad3` @13, `TransactTime` @16. Constant `TradSesEvent = 3` (Status Change).

## Instrument State Change, 13301 (p.76), MsgType `f`
`SecurityID` @8, `SecurityStatus` (965) @16, `SecurityTradingStatus` (326) @17, `MarketCondition` @18 (Y), `FastMarketIndicator` @19 (Y), `SecurityTradingEvent` (1174) @20 (N; 10/11 volatility interruption; cash), `SoldOutIndicator` (25155) @21 (N; 1 Sold Out; Continuous Auction Issuer cash products only), `Pad2` @22, `TransactTime` @24. Also announces intraday expiry. On entering an auction an Instrument State Change is sent immediately; on leaving, any Trade Report for auction trades precedes the state change.
Status values 6/7/12 (Knocked Out etc.) apply only to trading model "Continuous Auction Issuer" cash products; `SecurityTradingStatus` 214 Pre Call (Issuer and Specialist), 215 Call (Issuer), 216 Freeze (Specialist) likewise.

## Mass Instrument State Change, 13302 (p.71), MsgType `CO` (new in 8.0)
Applies one state to all instruments of an `InstrumentScopeProductComplex` (1544) within a product, with an exception list.
Header-level fields: `InstrumentScopeProductComplex` @8 (Y, 1–9 see [eobi-enums](eobi-enums.md)), `SecurityMassStatus` (30965) @9 (Y), `SecurityMassTradingStatus` (1679) @10 (Y), `MassMarketCondition` (28894) @11 (Y), `FastMarketIndicator` @12 (Y), `SecurityMassTradingEvent` (1680) @13 (N; 10/11), `MassSoldOutIndicator` (35155) @14 (N), `Pad1` @15, `TransactTime` @16, `LastFragment` (893) @24 (Y: 0 not last, 1 last), `NoRelatedSym` (146) @25 (Y), `Pad6` @26, then **SecMassStatGrp** from @32, 16 bytes per entry: `SecurityID` @+0 (Y, 8), `SecurityStatus` @+8, `SecurityTradingStatus` @+9, `MarketCondition` @+10, `SecurityTradingEvent` @+11, `SoldOutIndicator` @+12, `Pad3` @+13. The exception list may be split across several messages: collect all fragments up to `LastFragment = 1` (all share the same root content) and apply only then. Note the manual's table of contents lists this message under 8.5 while the 8.0 change log places it in 8.4.

## Add Complex Instrument, 13400 (p.79), MsgType `BP`
Published when a complex instrument is created/changed intraday. Empty book information is sent for any order maintenance activity on it. Full description only in T7 RDI/RDF; a late-starting consumer not applying intraday-created complex instruments may see book data for unknown instruments (§4.10).
`SecurityID` @8, `TransactTime` @16, `SecuritySubType` (762) @24 (N, 4 bytes signed; strategy type), `ProductComplex` (1227) @28 (Y; 2–4 only for option products), `ImpliedMarketIndicator` (1144) @29 (Y: 0 Not Implied, 3 Implied In Out), `NoLegs` (555) @30, `Pad1` @31, then **InstrmtLegGrp** from @32, 32 bytes per leg: `LegSymbol` (600) @+0 (4, signed; product id of the leg, underlying leg only), `Pad4` @+4, `LegSecurityID` (602) @+8 (8), `LegPrice` (566) @+16 (N; underlying leg only), `LegRatioQty` (623) @+24 (N, 4 bytes signed), `LegSecurityType` (609) @+28 (Y: 1 multi-leg, 2 underlying leg), `LegSide` (624) @+29 (Y), `Pad2` @+30. Constants: `SecurityUpdateAction = A`, `SecurityType = MLEG`, `LegSecurityIDSource = M`, `NoMarketSegments = 1`.

Related: [eobi-snapshot-and-recovery](eobi-snapshot-and-recovery.md) (product state vs available messages).
