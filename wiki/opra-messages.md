---
type: message
tags: [opra, messages, fields, enums]
sources: [raw/OPRA_Pillar_Output_Specification.pdf]
spec_version: "OPRA Binary Data Recipient Interface Specification v6.4c"
updated: 2026-12-10
---

# OPRA message formats, fields and enums

Source: `raw/OPRA_Pillar_Output_Specification.pdf` §4-7 (pp.17-65), App. E (pp.84-85). Framing and block header: [opra-pillar](opra-pillar.md). Lengths below are as printed in the spec tables (they include the 12-byte header).

## Message header (12 bytes, §4 p.17)
`Participant ID` (1, ASCII), `Message Category` (1), `Message Type` (1), `Message Indicator` (1), `Transaction ID` (4, reserved for internal use, ignore), `Participant Reference Number` (4, optional, may be 0). Length of all messages is fixed and given by Category (+ Indicator for quotes) except Administrative (`C`) which adds a 2-byte `Message Data Length` (§4 p.17).

### Participant ID (§4.01.1 p.18)
`A` NYSE American, `B` BOX, `C` Cboe, `D` MIAX Emerald, `E` Cboe EDGX, `G` MX2, `H` Nasdaq GEMX, `I` Nasdaq ISE, `J` Nasdaq MRX, `M` MIAX, `N` NYSE Arca, `O` OPRA (sent by SIAC on its behalf), `P` MIAX PEARL, `Q` Nasdaq Options Market, `S` MIAX Sapphire, `T` Nasdaq BX, `U` MEMX, `V` IEX, `W` Cboe C2, `X` Nasdaq PHLX, `Z` Cboe BZX. (The PDF table text is slightly garbled for `N`; read as NYSE Arca.)

### Categories (§4.01.2 p.19)
`a` Equity and Index Last Sale, `d` Open Interest, `f` Equity and Index End of Day Summary, `k` Long Quote, `q` Short Quote, `C` Administrative, `H` Control, `R` Series Mapping, `Y` Underlying Value.

## Message layouts
| Cat | Name | Total len | Fields after the 12-byte header (bytes) |
|---|---|---|---|
| `a` | Last Sale (§6.01 p.24) | 43 | Security Symbol 5, Reserved 1, Expiration Block 3, Strike Price Denominator Code 1, Strike Price 4, Volume 4, Premium Price Denominator Code 1, Premium Price 4, Trade Identifier 4 (future use, `0x00`), Trading Session Identifier 1 (new in 6.4; repurposed reserved byte), Reserved 3 |
| `d` | Open Interest (§6.02) | 30 | Symbol 5, Reserved 1, Expiration Block 3, Strike Denom 1, Strike 4, Open Interest Volume 4 |
| `f` | End of Day Summary (§6.03) | 72 | Symbol 5, Reserved 1, Expiration 3, Strike Denom 1, Strike 4, Volume 4, Open Interest Volume 4, Premium Denom 1, Open 4, High 4, Low 4, Last 4, Net Change 4, Underlying Denom 1, Underlying Price 8, Bid 4, Offer 4 |
| `k` | Long Quote (§6.04.1) | 43 | Symbol 5, Reserved 1, Expiration 3, Strike Denom 1, Strike 4, Premium Denom 1, Bid Price 4, Bid Size 4, Offer Price 4, Offer Size 4 (+ optional appendage) |
| `q` | Short Quote (§6.04.2) | 29 | Symbol 4, Expiration 3, Strike 2, Bid Price 2, Bid Size 2, Offer Price 2, Offer Size 2 (+ appendage). Strike denominator implied `A`, premium denominator implied `B`; only when symbol <=4 chars and all values fit 2-byte unsigned |
| `C` | Administrative (§6.05) | 14 + n | Message Data Length 2, Message Data (printable ASCII 32-126, max 200). One per block. Carries FLEX text (RFQ/QTE/LST/CXL/ADM/IND); equity/index admins on HSL 4 (regular) and 204 (GTH) |
| `H` | Control (§6.06) | 12 | header only; one per block |
| `R`/`A` | Series Mapping (§6.07 p.47) | 155 | Symbol 5, Expiration 3, Strike Denom 1, Strike 4, Multicast Line Number 2 (1-96), Reserved 128 |
| `Y` | Underlying Value (§6.08) | 27 | Symbol 5, Reserved 1, Index Value Denom 1, then Index Value 4 + Reserved 4 (type ` ` last-sale) or Bid Index Value 4 + Offer Index Value 4 (type `I`) |

Series Mapping delivery: published at start of day on each series' line and on dedicated line 220; also real time for series created intraday (before any other message for that series); not published for FLEX (symbol starting with a digit, which go over line 4 as admins). Mapping file `OPRASymbolMapping_YYYYMMDD_HHMMSS.csv` (comma-delimited, fields Symbol, Expiration Block, Reserved, Strike Price (explicit decimal), Multicast Line Number, Reserved) is generated ~19:00 and ~23:30 ET (App. E p.84-85).

### Quote appendages (BBO, §6.04.3-4 pp.33-34; App. D)
Single appendage (10 bytes): Participant ID 1, Denominator Code 1, Price 4, Size 4 (one best bid *or* offer). Double appendage (20 bytes): Best Bid Participant ID 1, Denom 1, Price 4, Size 4, then the same for Best Offer. Presence is signalled by the BBO Indicator in the Message Indicator byte: `C`,`G`,`K` = single best-offer appendage; `M`,`N`,`P` = single best-bid appendage; `O` = double appendage; all others none. Crossed (bid > offer) and locked (bid = offer) markets can be signalled. BBO ranking: price, then size, then (rest of App. D not read).

## Enums
### Last Sale message types (`a`, §6.01 pp.25-27)
`A` CANC, `B` OSEQ, `C` CNCL, `D` LATE, `E` CNCO, `F` OPEN, `G` CNOL, `H` OPNL, `I` AUTO, `J` REOP, `S` ISOI; `a` SLAN, `b` SLAI, `c` SLCN, `d` SCLI, `e` SLFT, `f` MLET, `g` MLAT, `h` MLCT, `i` MLFT, `j` MESL, `k` TLAT, `l` MASL, `m` MFSL, `n` TLET, `o` TLCT, `p` TLFT, `q` TESL, `r` TASL, `s` TFSL, `t` CBMO, `u` MCTP, `v` EXHT. Semantics (single-leg vs multi-leg vs stock-option, auction/cross/floor, ISO) are in the spec table; `u` and `v` trades do not update open/high/low/close. Type `v` (extended hours) is to be retired once all participants use Trading Session Identifier (note p.24).

### Quote message types (`k`,`q`, §6.04 p.30)
space Regular Trading, `F` Non-Firm, `I` Indicative Value, `R` Rotation, `T` Trading Halted, `A` Eligible for Automatic Execution, `B` bid has customer interest, `O` offer has customer interest, `C` both, `X` offer side not firm, `Y` bid side not firm.

### Control types (`H`, §6.06 p.43)
`C` Start of Day (Participant `O`), `E` Start of Summary, `F` End of Summary (any participant except `O`), `J` End of Day, `K` Reset Block Sequence Number, `L` Start of Open Interest, `M` End of Open Interest, `N` Line Integrity (at least every 10 s; may be more frequent), `P` DR Data Center Activation (all `O`).

### BBO Indicator `A`-`P` (§7.01 pp.51-52)
Letter encodes (best bid: no change / quote is best / appendage / none) x (best offer: same). Examples: `A` no change either side, `F` quote is both best bid and best offer, `L` no best bid and no best offer, `O` double appendage. Space = not included in BBO (currently unused). Full table: spec pp.51-52.

### Denominator codes (§7.13 p.56)
`A`=10 (1 decimal) `B`=100 `C`=1,000 `D`=10,000 `E`=100,000 `F`=10^6 `G`=10^7 `H`=10^8 (8 decimals) `I`=no fraction. Index value and premium price allow `A`-`G`,`I`; strike price `A`-`E`,`I`; underlying price all.

### Expiration Block (§7.14 p.57)
3 bytes: month (letter: calls `A`-`L` = Jan-Dec, puts `M`-`X` = Jan-Dec), day (1-31, binary), year (0-99, binary, year 2000 + n). Month encodes call/put.

### Other
- Trading Session Identifier (§7.35): `0` regular, `1` extended.
- Session Indicator (§7.31 / §3.05.5): see [opra-pillar](opra-pillar.md).
- Price/size fields: signed 4-byte (long quote, `a`, `f`), unsigned 2-byte (short quote). Bid size and price both zero = cancel of previous quote; a Zero Quote is price 0 size 0.
- Test symbols reserved (§7.30 p.62): CTA `ATEST CBO CBX CTEST IGZ MTEST NTEST PTEST ZBZX ZEXIT ZIEXT ZTEST ZTST ZVV ZXIET ZZK`, `01A`-`12A` etc.; Nasdaq `ZAZZT ZBZZT ZCZZT ZJZZT ZVZZC ZVZZT ZWZZT ZXZZT`.

Not ingested: §8 field-appearance matrix (pp.66-72), App. B symbol-to-line distribution, rest of App. D.

Related: [opra-pillar](opra-pillar.md), [opra-pillar-output-spec-6-4c](sources/opra-pillar-output-spec-6-4c.md).
