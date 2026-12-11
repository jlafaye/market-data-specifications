---
type: protocol
tags: [sip, utp, utdf, uqdf, nasdaq, us-equities, consolidated, sale-condition]
sources: [raw/UTP_Data_Feed_Services_Specification_v4.1.pdf]
spec_version: "UTP Data Feed Services Specification v4.1 (UTDF + UQDF), September 2026"
updated: 2026-12-11
---

# UTP SIP data feeds: UTDF (trades) and UQDF (quotes)

Source: `raw/UTP_Data_Feed_Services_Specification_v4.1.pdf` (61 pp; read §1-3 in detail, administrative/control messages only skimmed). Summary: [sip-specs](sources/sip-specs.md). The UTP Plan SIP (Nasdaq-operated) consolidates trades (UTDF) and quotes (UQDF) for **Nasdaq-listed** securities (Tape C). The other tapes are on the CTA feeds: [cta-sip-cts-cqs-pillar](cta-sip-cts-cqs-pillar.md). Why it matters for block/retail detection: [us-equities-block-trades-and-rpi](us-equities-block-trades-and-rpi.md).

## Transport and types (§1)
- Every message from the SIP is sequenced and delivery is "guaranteed by the lower level INET **MoldUDP64** protocol" (the MoldUDP64 spec itself is not in the sources).
- Numbers are **unsigned big-endian**: `short` 2, `int` 4, `long` 8 bytes. Prices in `long` fields have 6 implied decimals, in `short` fields 2 implied decimals; volumes in `long` fields have 6 implied decimals (fractional shares). ASCII alpha fields left-justified, space-padded.
- **Timestamps are `long`, nanoseconds since the UNIX epoch.**
- Operating hours: from 2026-12-06 the SIP runs 23 hours x 5 days, Sunday 21:00 to Friday 20:00 ET with a one-hour nightly maintenance window about 20:00-21:00 ET (§1 Overview). New **Enhanced Symbol Directory** message (`A`/`F`) with `mpiTick`, new issue indicator (IPO), ETP flag, trading state, halt reason, Reg SHO action (SEC minimum price increment rule from Nov 2027).

## Message header (§2.1, 29 bytes)
`version` @0 (1), `msgCategory` @1 (1), `msgType` @2 (1), `orig` @3 (1; originating market center, `D` = FINRA), `subMarketId` @4 (1; which TRF when `orig = D`), `sipTime` @5 (8; time the SIP produced the outbound message), `timestamp1` @13 (8; participant time, passed through), `partToken` @21 (8; SIP internal, ignore).
- `timestamp1`: from an exchange, the **matching engine publication timestamp** of the transaction (exchanges' clocks accurate within 100 microseconds or better); from FINRA ADF/TRF, the **execution time reported by the FINRA member**, converted from seconds or milliseconds to nanoseconds.
- Trade messages add `timestamp2` @29 (8): the FINRA facility's own publication time on its proprietary feed, 0 if none.

## Message types (§1.3)
| Cat/Type | Name | Feed |
|---|---|---|
| `Q`/`M` | FINRA ADF market participant quote | quote |
| `Q`/`A`, `Q`/`B` | Odd Lot quote short/long (since 2026-04-27) | quote |
| `Q`/`C`, `Q`/`D` | Combined (protected + odd lot) quote short/long | quote |
| `T`/`M`, `T`/`N` | Trade report short/long (fractional volume since 2026-02-23) | trade |
| `T`/`O` | Trade cancel/error | trade |
| `T`/`P` | Trade correction | trade |
| `T`/`Q` | Prior day as-of trade | trade |
| `A`/`A`,`H`,`K`,`B`,`F`,`V`,`P`,`C`,`D`,`U`,`R`,`E` | general admin, CROSS SRO trading action, market center trading action, issue symbol directory (`B`; enhanced `F`), Reg SHO restricted, LULD price band, MWCB decline/status, closing trade summary, session close recap, auction collar | mixed |
| `V`/`V` | Total consolidated and market center volume | trade |
| `C`/`I`,`J`,`O`,`C`,`Z`,`X`,`S`,`P` | start/end of day, session open/close, end of transmissions, end of trade reporting, end of consolidated last sale eligibility (16:00:10 ET), quote wipe-out | mixed |

## Trade Report (§2.3.1-2.3.2)
**Short (`TM`, 67 bytes):** header 29 + `timestamp2` @29 + `symbol` @37 (5) + `tradeId` @42 (8) + `price` @50 (2, 2 decimals) + `volume` @52 (8, 6 decimals) + `cond` @60 (4, Sale Condition) + `tradeThrExempt` @64 (1) + `consPriceChangeInd` @65 (1) + `partPriceChangeInd` @66 (1). Used only if symbol <= 5 chars, price <= $655.35 at 2 decimals, and the sale-condition modifier is not `R`.
**Long (`TN`, 81 bytes):** `symbol` @37 (11), `tradeId` @48, `price` @56 (8, 6 decimals), `volume` @64 (8), `trcond` @72 (4), `tradeThrExempt` @76, `saleDays` @77 (2; seller's sale days when condition `R`), price change indicators @79-80.
`tradeId` is unique per (orig, subMarketId, symbol, session). Cancel/Error `TO` (146 bytes) and Correction `TP` (176 bytes) carry the original trade fields plus refreshed consolidated and participant high/low/last/volume; Prior Day As-Of `TQ`.

## Trade field code values (§3.10-3.16)
- **Consolidated Price Change Indicator** (`consPriceChangeInd`) and **Participant Price Change Indicator** (`partPriceChangeInd`), same bit pattern: `0` no prices changed, `1` last, `2` low, `3` last and low, `4` high, `5` last and high, `6` high and low, `7` all (consolidated or participant respectively).
- **Trade Through Exempt** (`tradeThrExempt`): `X` = Rule 611 trade-through exempt, space = not exempt.
- **Trade Cancel Type** (`cancelType`, `TO`): `C` cancel, `E` error.
- **As-Of Action** (`asOfAction`, `TQ`): `A` as-of trade addition, `C` as-of trade cancel.
- **Market Center Close Indicator:** `M` closing price based on an `M` sale condition transaction, space otherwise. **Special Condition** (closing summary): `O` one-sided NBBO at close, `H` halt in effect at close, `M` no eligible quotes at close, space none.
- `saleDays` (seller's sale days) is set only when the sale condition is `R`; otherwise zero.

## Sale Condition (§3.14, pp.47-52): the four-byte field
Byte 1 **Settlement type**: `@` regular, `C` cash, `N` reserved, `R` seller, `Y` yellow flag. Byte 2 **Reason for trade-through exemption**: `F` intermarket sweep, `O` opening prints, `4` derivatively priced, `5` re-opening prints, `6` closing prints, `7` qualified contingent trade, `8` placeholder 611 exempt, `9` corrected consolidated close (listing market only, volume 0). Byte 3 **Extended hours / sold**: `T` Form T, `L` sold last, `Z` sold (out of sequence), `U` extended hours sold out of sequence. Byte 4 **SRO trade detail**: `1` stopped stock, `A` acquisition, `B` bunched, `D` distribution, `E` placeholder, `G` bunched sold, `H` price variation, **`I` odd lot trade**, `K` Rule 155 (AMEX), `M` official close, `P` prior reference price, `Q` official open, `S` split, `V` contingent, `W` average price, `X` cross/periodic auction. Unused bytes are spaces.
Effect on statistics (matrix §3.14.2): `C`, `H`, `I`, `R`, `T`, `U`, `V`, `W`, `7` update volume only (no high/low/last); `M` and `Q` affect only the market center's own close/open; `G`, `P`, `Z`, `4` update high/low but last only if it is the first or only last-sale-eligible trade; `X` and regular sales update everything. With several conditions, any "No" wins. `Trade Through Exempt` flag `X` = Rule 611 exempt, restricting byte combinations (§3.14.4).
Odd lots (note 6): a current-day report with volume below a round lot is rejected unless condition is `I`.
Full table with the CTS equivalents: [us-sip-sale-conditions](us-sip-sale-conditions.md).
**No sale condition identifies a "block" trade** in UTDF. Closest are `K` (Rule 155, an AMEX-specific legacy code), `G`/`B` bunched trades, and `W` average price.

## Quotes and retail interest (§2.2, §3.7)
Round-lot-based sizes since 2025-11-03: "Quotation Size represented in the number of actual shares, rounded down to the nearest multiple of the round lot size". Short combined quote `QC` header + `symbol` @29 (5), protected `bidPrice`/`bidSize`/`askPrice`/`askSize` as 2-byte values, `quoteCond` @42, `sipGenUpdate` @43, then retail interest and appendages (NBBO, FINRA ADF MPID, BOLO = Best Odd Lot Order, odd lot price level attachments); full layouts not ingested.
**Retail Interest Code** (§3.7): space not applicable, `A` retail interest on bid quote, `B` on ask quote, `C` on both bid and ask.

## Version notes
Revision history (§4): fractional trade reporting live 2026-02-23; odd lot quotes and combined quotes live 2026-04-27; round-lot changes 2025-11-03; the document's current revision (4.1, Sept 2026) revised the Trading Action Code. Older UTP spec versions (3.0a-3.0c) exist; this is the newest found.

Related: [timestamp-resolution-comparison](timestamp-resolution-comparison.md), [nasdaq-totalview-itch](nasdaq-totalview-itch.md), [cboe-us-multicast-pitch](cboe-us-multicast-pitch.md).
