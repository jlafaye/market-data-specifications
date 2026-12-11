---
type: protocol
tags: [sip, cta, cts, cqs, pillar, nyse, us-equities, consolidated, sale-condition]
sources: [raw/CTS_Pillar_Output_Specification_v2.11b.pdf, raw/CQS_Pillar_Output_Specification_v2.11b.pdf]
spec_version: "CTS and CQS Pillar Multicast Output Binary Specifications v2.11b, 2026-01-29"
updated: 2026-12-11
---

# CTA SIP: CTS (trades) and CQS (quotes) Pillar multicast output

Sources: `raw/CTS_Pillar_Output_Specification_v2.11b.pdf` (110 pp) and `raw/CQS_Pillar_Output_Specification_v2.11b.pdf` (106 pp), both by SIAC (processor of the Consolidated Tape Association plans). Summary: [sip-specs](sources/sip-specs.md). Read: CTS front matter, framing, message header, trade/prior-day layouts and the Sale Condition field description; CQS front matter, framing and the Retail Interest Indicator field. **Not read in detail**: CTS summary/market-status/administrative messages, most CQS quote layouts and appendage tables, appendices (BBO overview, BOLO appendix G), routing tables beyond the headline.

Scope: CTS/CQS consolidate **Tape A (NYSE-listed)** and **Tape B (NYSE Arca/American/other-listed)** equities (Network A and Network B, each on its own set of multicast lines by symbol range); Nasdaq-listed (Tape C) is on [utp-sip-data-feed](utp-sip-data-feed.md). Block/retail detection: [us-equities-block-trades-and-rpi](us-equities-block-trades-and-rpi.md).

## Framing (§3, shared by CTS and CQS)
- One transmission block per IP multicast packet. **Block header 20 bytes:** `Version` (1), `Block Size` (2), `Data Feed Indicator` (1), `Retransmission Indicator` (1), `Block Sequence Number` (4), `Messages In Block` (1), **`SIP Block Timestamp` (8, 2 x Integer)**, `Block Checksum` (2).
- All numbers **big-endian**; short prices 2 implied decimals, long prices 6 implied decimals; unused numeric fields are 0.
- **`SIP Block Timestamp`:** pair of integers, seconds since 1970-01-01 UTC then the nanosecond part; the SIP time at which processing of the block completed; for retransmissions the time the first message of the block was originally processed. The protocol "synchronizes slave clocks to a master clock" for sub-microsecond precision.
- Block Sequence Number rolls over after 4,294,967,295; it carries the Message Sequence Number of the first message; resets on DR activation or cold restart (same pattern as [opra-pillar](opra-pillar.md): CTS/CQS and OPRA are all SIAC Pillar outputs).
- Output is on 12 multicast lines per network (A: lines 1-12, B: lines 1-12 plus index lines; the spec's routing text also mentions twenty-four/twenty-six lines depending on section; the exact count is `TODO: not specified consistently in the pages read`).

## Message header (§4, 26 bytes)
`Message Length` (2), `Message Category` (1), `Message Type` (1), `Participant ID` (1), **`Timestamp 1` (8, 2 x Integer)**, `Message ID` (1), `Transaction ID` (4), `Participant Reference Number` (8, signed).
- `Timestamp 1` (§4.4) = participant-provided time as seconds + nanoseconds since the epoch. From an exchange it is the **exchange matching-engine publication timestamp** (clocks accurate to 100 microseconds or better); from a FINRA TRF/ADF it is the execution time reported by the member; for control and market status messages it is the current SIP time.
- Participant IDs: `A` NYSE American, `B` Nasdaq BX, `C` NYSE National, `D` FINRA ADF, `F` Texas Stock Exchange (added 2.11b), `G` 24X (added 2.11a), `H` MIAX Pearl, `I` ISE, `J` **Cboe EDGA**, `K` **Cboe EDGX**, `L` LTSE, `M` NYSE Texas, `N` NYSE, `P` NYSE Arca, `S` CTS itself, `T` Nasdaq, `U` MEMX, `V` IEX, `W` CBSX, `X` Nasdaq PSX, `Y` **Cboe BYX**, `Z` **Cboe BZX**.

## CTS trade messages (category `T`)
Types: `A` Auction Status, `S` Trading Status, `C` Trade Correction, `L` Long Trade, `T` Short Trade, `X` Trade Cancel/Error, and fractional-volume variants `R` (Long), `H` (Short), `O` (Correction), `E` (Cancel/Error); several integer-volume types are marked "to be descoped". Prior-day messages are category `P` (`T` Prior Day Trade, `R` fractional, `X` cancel/error, `E`).
**Long Trade** (`T`/`L`, 46 bytes after the header): `Security Symbol` (11), `Instrument Type` (1), `Sale Condition` (4), `Trade Price` (8, Long), `Trade Volume` (4, Integer), `Seller's Sale Days` (1), `Stop Stock Indicator` (1), `Trade Through Exempt Indicator` (1), `Trade Reporting Facility ID` (1), **`Timestamp 2` (8)**, `Short Sale Restriction Indicator` (1), `Primary Listing Market Participant ID` (1), `Financial Status Indicator` (1), `Held Trade Indicator` (1), `Consolidated High/Low/Last Indicator` (1), `Participant Open/High/Low/Last Indicator` (1). **Fractional Long** (`T`/`R`, 50 bytes) replaces the 4-byte volume with an 8-byte `Fractional Trade Volume`. `Timestamp 2` is the FINRA facility's own time for TRF/ADF trades.
**Held trade:** a trade reported by a non-primary market during a regulatory halt on the primary market; CTS holds it until after the primary market closes; `Held Trade Indicator` says whether it qualifies for last price when disseminated.

## Sale Condition (field descriptions pp.82-84)
Single character in short formats (with a `Sale Condition Category`), four characters in multicast long formats (Category 1 settlement, 2 trade-through-exemption reason, 3 extended hours/sequence, 4 SRO trade detail, space where unused).
Codes and their impact on consolidated last/high-low/open and participant statistics (YES/NO; volume always updated unless noted): space regular sale; `B` average price trade (volume only); `C` cash trade; `E` automatic execution; `F` intermarket sweep; `H` price variation (volume only); **`I` odd lot trade (volume only)**; **`K` Rule 127 (NYSE only) or Rule 155 (NYSE American only)** (updates all statistics); `L` sold last; `M` market center official close; `N` reserved; `O` market center opening trade; `P` prior reference price; `Q` market center official open; `R` seller; `T` extended hours trade; `U` extended hours sold (out of sequence); `V` contingent; `X` cross/periodic auction trade; `Z` sold (out of sequence); `4` derivatively priced; `5` market center reopening; `6` market center closing; `7` qualified contingent trade; `8` reserved; `9` corrected consolidated close per listing market. Notes #2-#4 qualify some codes (e.g. `Z`, `P`, `4` update last only if the only qualifying last; opening/regular conditions update the open only if it is the first qualifying trade of the day). With multiple conditions a single "NO" prevails.
**`K` is the only code in this feed tied to a block-type exchange rule**: the spec states only "Rule 127 (NYSE Only) or Rule 155 (NYSE American only)" and does not say what those rules cover or call them block trades (`TODO: not specified in sources`). From general knowledge, not the spec, NYSE Rule 127 concerns block crosses outside the prevailing quote.

Full side-by-side table with UTP: [us-sip-sale-conditions](us-sip-sale-conditions.md).

## Trade field code values (field descriptions pp.65-94)
- **Instrument Type:** `0` CTA eligible equity, `1` local issue, `2` corporate bond, `3` government bond.
- **Trade Through Exempt Indicator:** `0` not a trade-through exemption, `1` trade-through exemption (Rule 611). It "will not have an effect on whether a trade qualifies" for high/low/last/open: "Only the Sale Condition determines if a trade qualifies". (Contrast UTP, which uses `X` or space.)
- **Consolidated High/Low/Last Price Indicator:** `A` none, `B` high, `C` low, `D` last, `E` high and last, `F` low and last, `G` high, low and last, `H` high and low.
- **Participant Open/High/Low/Last Indicator:** `A` none, `B` high, `C` low, `D` last, `E` high/last, `F` low/last, `G` unused, `H` open, `I` open/high, `J` open/low, `K` open/high/low/last, `L` open/last, `M` open/high/low, `N` open/high/last, `O` open/low/last, `P` high/low, `Q` high/low/last.
- **Cancel/Error Action:** `1` cancel (buyer and seller agree to cancel), `2` error (a trade that never took place was reported). Corrections are not applied to a cancelled or errored trade; a correction to one must be entered as a new trade.
- **Stop Stock Indicator:** `0` not applicable, `1` stop stock (execution of an order for which the trading center had guaranteed a price at receipt).
- **Short Sale Restriction Indicator:** space not in effect, `A` activated, `C` continued, `D` deactivated, `E` in effect (triggered by a 10% drop from the previous close; stays in effect for the rest of the day and the next day).
- **Held Trade Indicator:** space not applicable; `A`, `B`, `C` as follows (the spec marks the code table with asterisks and a footnote "Indicator Code currently not in use"; which codes it refers to is unclear in the extracted text): `A` held during a primary market halt, not usable as last sale for the participant or consolidated; `B` usable as last sale for the participant only; `C` usable for both participant and consolidated.
- **Trade Reporting Facility ID:** space not applicable (bonds, local issues, non-TRF trades); `B` FINRA/Nasdaq TRF Chicago, `N` FINRA/NYSE TRF, `T` FINRA/Nasdaq TRF Carteret; other letters are listed as "Not Currently Active".
- **Seller's Sale Days:** 2 to 60 days (byte). **IPO** flag and **Test** flag: `0`/`1`.
- **Participant ID** (used in `Last Participant ID`): see the list above.

## CQS quote messages (category `Q`)
Short/long quote formats, round lot quotes with optional odd lot information (new types `P` short, `K` long), FINRA ADF quote with FINRA BBO, odd lot quotes (`R` short, `M` long, `T` extended), NBBO and Best Odd Lot Order (BOLO) appendages, odd lot price level appendages. Since 2025-11-03 under the Reg NMS amendment, size fields are in **shares, not lots**.
**Retail Interest Indicator** (CQS field, 1 byte Char; present in several quote layouts): "When Retail Price Improvement (RPI) interest is priced better than the Protected Best Bid or Offer (PBBO) by a minimum of $0.001, an indication of interest on the Bid, Offer, or both ... will identify that interest will be eligible to interact with incoming Retail Order interest." Values: space not applicable, `A` retail interest on bid quote, `B` on offer quote, `C` on both. (Note: the UTP spec defines the same codes as `A` bid, `B` ask, `C` both.)

## Revision highlights
v2.11b (2026-01-29): price field maximum values updated, Symbol Reference Data now populates the MPI value, Texas Stock Exchange participant code. v2.11a (2025-06-06): 24X added. Earlier: fractional share volume messages, odd lot quotes and BOLO overview (2.11), Block Sequence Number rollover raised to 4,294,967,295 and carrying the Message Sequence Number (earlier history entries).

Related: [utp-sip-data-feed](utp-sip-data-feed.md), [timestamp-resolution-comparison](timestamp-resolution-comparison.md), [cboe-us-multicast-pitch](cboe-us-multicast-pitch.md).
