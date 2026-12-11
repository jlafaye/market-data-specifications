---
type: analysis
tags: [us-equities, block-trades, retail-price-improvement, rpi, sale-condition, sip, itch, pitch]
sources: [raw/NQTVITCHSpecification.pdf, raw/Cboe_US_Equities_Options_Multicast_PITCH_Specification.pdf, raw/UTP_Data_Feed_Services_Specification_v4.1.pdf, raw/CTS_Pillar_Output_Specification_v2.11b.pdf, raw/CQS_Pillar_Output_Specification_v2.11b.pdf]
spec_version: "ITCH 5.0; Cboe PITCH 2.41.87; UTP 4.1; CTS/CQS 2.11b"
updated: 2026-12-11
---

# Detecting block trades and retail price improvement in US equities feeds

Answers a query of 2026-12-11, updated after the SIP specs were ingested. Pages: [nasdaq-totalview-itch](nasdaq-totalview-itch.md), [cboe-us-multicast-pitch](cboe-us-multicast-pitch.md), [utp-sip-data-feed](utp-sip-data-feed.md), [cta-sip-cts-cqs-pillar](cta-sip-cts-cqs-pillar.md).

## Retail price improvement (RPI)
| Feed | Where | Encoding |
|---|---|---|
| Cboe PITCH (BYX, EDGX) | Retail Price Improvement message `0x98` | `Symbol` + flag: `B` buy-side RPI, `S` sell-side, `A` both, `N` none. Sent when a resting RPI order is priced better than the NBBO; no price or size |
| Cboe PITCH orders | Add Order (expanded) fields | `Customer Indicator` `R` = Retail Priority order (EDGX equities); `ParticipantID` `RTAL` = retail-specified orders |
| Nasdaq ITCH 5.0 | RPII message `N` | `Interest Flag` `B`, `S`, `A`, `N`; the RPI program ended 2014-12-31 per the spec's revision log |
| SIP, UTP (UQDF) | **Retail Interest Code** in quote messages | space n/a, `A` on bid, `B` on ask, `C` both |
| SIP, CTA (CQS) | **Retail Interest Indicator** quote field | same values; defined as RPI interest priced better than the PBBO by at least $0.001, eligible to interact with incoming retail orders |

How to detect: track the flag per symbol (and per side). Exchange feeds tell you *which exchange* has the interest via the message source; the SIP tells you it exists on a protected quote from a given participant (`orig` in UTP, `Participant ID` in CTA). None of these feeds identifies individual retail *executions*; the execution itself appears as an ordinary trade.

## Block trades
**No US feed in the wiki has an explicit "block trade" flag.**
- **SIP sale conditions** (full table: [us-sip-sale-conditions](us-sip-sale-conditions.md)) are the richest signal. UTDF/CTS four-character sale conditions mark odd lots (`I`), average price (`W`/`B`), cross/periodic auction (`X`), contingent (`V`), qualified contingent (`7`), bunched (`B`/`G` in UTP), price variation (`H`) and so on. The only exchange-rule code resembling a block type is **`K`**: CTS "Rule 127 (NYSE Only) or Rule 155 (NYSE American only)"; UTP lists `K` as "Rule 155 Trade (AMEX)". The specs do not define "block".
- **Size** is therefore the practical test: compare trade volume (UTDF `volume`, 6 decimals; CTS `Trade Volume` / fractional volume) with your own threshold, or with the symbol's round lot size (UTP §3.30, ITCH Stock Directory `Round Lot Size`). Trades with sale condition `I` are below one round lot by definition (UTP note 6).
- **Venue clues:** SIP trades from FINRA carry `orig = D` and a `subMarketId` (TRF) in UTP, and a `Trade Reporting Facility ID` in CTS; off-exchange prints are where many negotiated or block-sized trades appear, but the specs do not say so.
- **Exchange feeds:** ITCH Trade (`P`) and Cross Trade (`Q`) messages, and PITCH Trade/Order Executed messages, carry quantity and price only; PITCH Execution Id first character shows the match type (`C` auction fill, `M` Cboe Market Close, `P` periodic auction, `R` routed), not block-ness.
- **Trade reporting side:** the Cboe Europe feeds do have explicit flags (`LRGS` large in scale, `NEGO` negotiated), but those are European. See [cboe-europe-aggregated-depth-feed](cboe-europe-aggregated-depth-feed.md).

## Caveats
- Sale-condition effects on last/high/low differ by code; a block-size trade tagged with a "no update" condition (e.g. `W`, `C`, `T`, `V`) will not move the consolidated last price.
- Definitions of "block" in rules (NYSE Rule 127 etc.) are outside the ingested specs.
