---
type: protocol
tags: [cboe, europe, tape, rts1, rts2, apa, botc, capa, kafka, transparency]
sources: [raw/Cboe_Europe_RTS_Realtime_Feed_Specification.pdf]
spec_version: "Cboe Titanium Europe Aggregated Depth Feed Specification v1.0.7, 2026-02-19"
updated: 2026-12-11
---

# Cboe Europe Aggregated Depth Feed (European "tape", incl. BOTC)

Source: `raw/Cboe_Europe_RTS_Realtime_Feed_Specification.pdf` (about 20 pp, read in full). Summary: [cboe-europe-aggregated-depth-feed-spec](sources/cboe-europe-aggregated-depth-feed-spec.md).

This is **not a binary exchange feed**. It is a regulatory transparency feed: CSV-like ASCII records delivered over **Apache Kafka on AWS (eu-west-2, London)**. It publishes pre-trade (5-level aggregated depth, auction indicatives) and post-trade (trades and APA trade reports) data under ESMA/FCA RTS 1 (equities, ETFs) and RTS 2 (ETCs, ETNs) for the Cboe Europe venues and APAs (§2-3). A separate 15-minute delayed feed has its own spec (not in sources) (§2.4).

**BOTC** = segment MIC of the **Cboe UK APA** (Approved Publication Arrangement) trade reports (§3.3, §5.2). **CAPA** = Cboe NL APA (EU).

## Venues and segment MICs (§3.3 p.5-6)
| Venue | Segment MIC | Description |
|---|---|---|
| BXE | `BATS` | Lit book |
| CXE | `CHIX` | Lit book |
| DXE | `CEUX` | Lit book |
| BXE / CXE / DXE | `BATD` / `CHID` / `CEUD` | Dark books |
| BXE / DXE | `BATP` / `BEUP` | Periodic Auction Book (PAB) |
| BXE / CXE / DXE | `BATF` / `CHIO` / `CEUO` | Off-book trade reports |
| Cboe BIDS Europe | `LISX`, `LISZ`, `XWAP`, `VWAP` | BIDS UK/Europe LIS and VWAP MTF trade reports |
| APA | `CAPA` / `BOTC` | Cboe NL APA / Cboe UK APA trade reports |

MTF trade reports from other MTFs reported via Cboe's APAs carry the MTF's segment MIC as venue of execution and Trading System `OTHR`.
**Source inconsistency:** the venue table gives BXE lit as `BATS`, but the Kafka topics and an example use `BATE` (e.g. `eqt-pretrade-bate-euw2`); the glossary also describes both BXE and CXE as "UK" and DXE as EU (Netherlands). Which MIC identifies BXE lit in the data is `TODO: not specified in sources`.

## Format (§3.4 p.6)
UTF-8 ASCII, comma-separated fields, LF-terminated records, variable-length fields up to a stated maximum, decimal numbers without thousands separators, **timestamps `YYYY-MM-DD HH:MM:SS.ffffff` (ISO 8601, microsecond precision)**. Prices: 4 decimal places for on-exchange trades, **7** for APA trade reports. Revision 1.0.4 (2026-01-30) "change timestamp precision from nanoseconds to microseconds". Time zone of the timestamps: `TODO: not specified in sources`.

## Pre-trade record (§4.1 p.7-8; 13 fields)
1 `Update Date and Time` (26; when the order was received, cancelled or modified), 2 `Instrument Identification Code` (12, ISIN), 3 `Side` (4: `BUYL`, `SELL`), 4 `Price` (18), 5 `Price Currency` (3), 6 `Price Notation` (4: `MONE`, `PERC`, `YIEL`, `BAPO`), 7 `Quantity` (18), 8 `Quantity Currency` (3), 9 `Aggregated Number of Orders and Quotes` (18), 10 `Venue` (4, segment MIC), 11 `Trading System` (4), 12 `Trading System Phase` (4), 13 `Publication Date and Time` (26).
- Lit CLOB: **5 price levels per side** (one row per level). PAB and Closing Cross (3C): a single row with the indicative auction price and size.
- **Price level invalidation:** a level that leaves the top 5 or is removed is re-published for that price with quantity 0 and order count 0.
- Dark books are exempt from pre-trade transparency and are not published.

## Post-trade records (§5, pp.9-12)
| Record | Fields (in order) |
|---|---|
| Equity/ETF, on-exchange (12) | `Trading Date and Time`, ISIN, `Price`, `Price Currency`, `Price Notation`, `Quantity`, `Venue of Execution`, `Trading System`, `Publication Date and Time`, `Venue of Publication`, `Transaction Identification Code` (52), `Flags` (double-quoted, comma-separated 4-char flags) |
| ETN/ETC, on-exchange (17) | adds `Missing Price` (`PNDG`), `Quantity Notation` (`SHRS`/`UNIT`), `Notional Amount`, `Notional Currency`, `Number of Transactions` |
| Equity/ETF, APA (14) | `Venue of Execution` is `SINT` (Systematic Internaliser), `XOFF` (off-venue) or an MTF MIC; adds `Missing Price`, `Third-Country Trading Venue of Execution`; `Trading System` blank for `SINT`/`XOFF` |
| ETN/ETC, APA (16) | adds `Quantity in Measurement Unit`, `Notional Amount`, `Notional Currency`, `Third-Country Trading Venue of Execution`, no Trading System |

Examples from the spec: `2026-01-08 11:22:45.987654,BARCl,185.2000,,GBP,MONE,1000,XOFF,,CLOB,2026-01-08 11:22:45.987655,BOTC,DEFGH456,"NEGO"` (the example shows `CLOB` in the Trading System position although §7.1.1 says it must be blank for off-venue trades; flagged as a source inconsistency).

## Flags (§6)
Amendment: `CANC`, `AMND`. Trade type: `BENC` benchmark, `NPFT` non-price-forming, `TNCP` not contributing to price discovery, `SDIV` special dividend, `ALGO`, `PRIC` price reference waiver, `NEGO` negotiated. Deferral: `LRGS` large in scale, `DEFF` deferred publication.

## Trading System and Phase (§7)
`Trading System`: `CLOB` (also used for dark books and hybrids of CLOB + auction), `QDTS`, `PATS` (PAB and 3C), `RFQT`, `HYBR`, `OTHR` (off-book and MTF trade reports). `Trading System Phase`: `COTR` continuous, `SOAU` opening auction, `SCAU` closing auction, `SIAU` intraday auction, `UAUC` unscheduled auction (volatility), `ODAU` on-demand auction (PAB), `UDUC` undefined, `MACT` at market close, `OMST` out of main session (incl. 3C), `OTSP` other. Cboe mapping: lit CLOB `COTR`, opening `SOAU`, closing `SCAU`, 3C `OMST`, PAB `ODAU`, volatility auction `UAUC` (§7.2.1). UK MiFIR does not require these two fields but they are always included.

## Connectivity (§8 pp.17-18)
Kafka brokers on AWS MSK in eu-west-2 (three brokers, TLS port 9094, replication factor 3; credentials from Cboe Europe Market Data Services). Topic pattern `<instrument class>-<data type>-<venue mic>-<aws region>`, lowercase, e.g. `eqt-pretrade-bate-euw2`, `neqt-trade-chix-euw2`, `eqt-trade-botc-euw2` (UK APA), `eqt-trade-botc-mtf-euw2` (UK MTF trade reports), `eqt-trade-capa-euw2` (EU APA). `eqt` = equities and ETFs, `neqt` = ETNs and ETCs. No pre-trade topics for APAs.

Related: [cboe-trf-boe-2](cboe-trf-boe-2.md) (how trade reports are submitted), [timestamp-resolution-comparison](timestamp-resolution-comparison.md).
