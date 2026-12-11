---
type: message
tags: [nasdaq, itch, admin, reference-data]
sources: [raw/NQTVITCHSpecification.pdf]
spec_version: "TotalView-ITCH 5.0"
updated: 2026-12-10
---

# ITCH 5.0: system and stock-related messages

Common header (offsets 0–10): `Message Type`, `Stock Locate` @1 (2), `Tracking Number` @3 (2), `Timestamp` @5 (6). Source: `raw/NQTVITCHSpecification.pdf` §1.1–1.2 (doc pp.4–12). Code values: [itch-reference-codes](itch-reference-codes.md).

## System Event `S` (§1.1, p.4), 12 bytes
`Event Code` @11 (1). Stock Locate always 0. Codes: `O` start of messages, `S` start of system hours, `Q` start of market hours, `M` end of market hours, `E` end of system hours, `C` end of messages.

## Stock Directory `R` (§1.2.1, pp.5–7), 39 bytes
Sent at start of day for all active symbols; populate Financial Status Indicator (required display field) and Market Category (recommended display field).
| Field | Off | Len | Values |
|---|---|---|---|
| Stock | 11 | 8 | symbol |
| Market Category | 19 | 1 | `Q` Global Select, `G` Global, `S` Capital Market, `N` NYSE, `A` NYSE American, `P` NYSE Arca, `Z` BATS Z, `V` IEX, space n/a |
| Financial Status Indicator | 20 | 1 | `D`,`E`,`Q`,`S`,`G`,`H`,`J`,`K`,`C`,`N`; space for non-Nasdaq-listed |
| Round Lot Size | 21 | 4 | Integer |
| Round Lots Only | 25 | 1 | `Y`/`N` |
| Issue Classification | 26 | 1 | Appendix D |
| Issue Sub-Type | 27 | 2 | Appendix E |
| Authenticity | 29 | 1 | `P` live/production, `T` test |
| Short Sale Threshold Indicator | 30 | 1 | `Y`,`N`, space (Rule 203(b)(3)) |
| IPO Flag | 31 | 1 | `Y`,`N`, space (FINRA 5131(b)) |
| LULD Reference Price Tier | 32 | 1 | `1` Tier 1, `2` Tier 2, space |
| ETP Flag | 33 | 1 | `Y`,`N`, space |
| ETP Leverage Factor | 34 | 4 | Integer, rounded down (1 = 1–1.99); used for LULD Tier 1 bands |
| Inverse Indicator | 38 | 1 | `Y`,`N` |
Only live issues should be shown on public displays.

## Stock Trading Action `H` (§1.2.2, p.8), 25 bytes
`Stock` @11 (8), `Trading State` @19 (1): `H` halted (all US markets), `P` paused (Nasdaq-listed only), `Q` quotation-only period, `T` trading on Nasdaq. `Reserved` @20 (1). `Reason` @21 (4, Alpha). A pre-open spin sends `T` for every eligible security; a security absent from that spin must be treated as halted at start of system hours.

## Reg SHO Restriction `Y` (§1.2.3, p.9), 20 bytes
`Stock` @11 (8), `Reg SHO Action` @19 (1): `0` no test, `1` restriction in effect (intraday price drop), `2` restriction remains in effect. Note the spec calls the stock-locate field "Locate Code" in this table.

## Market Participant Position `L` (§1.2.4, pp.9–10), 26 bytes
`MPID` @11 (4), `Stock` @15 (8), `Primary Market Maker` @23 (1, `Y`/`N`), `Market Maker Mode` @24 (1: `N` normal, `P` passive, `S` syndicate, `R` pre-syndicate, `L` penalty), `Market Participant State` @25 (1: `A` active, `E` excused/withdrawn, `W` withdrawn, `S` suspended, `D` deleted).

## MWCB Decline Level `V` (§1.2.5.1, p.10), 35 bytes
Stock Locate 0. `Level 1` @11 (8), `Level 2` @19 (8), `Level 3` @27 (8): all `Price (8)` (8 implied decimals).

## MWCB Status `W` (§1.2.5.2, pp.10–11), 12 bytes
`Breached Level` @11 (1): `1`, `2` or `3`.

## IPO Quoting Period Update `K` (§1.2.6, p.11), 28 bytes
`Stock` @11 (8), `IPO Quotation Release Time` @19 (4, seconds since midnight), `IPO Quotation Release Qualifier` @23 (1: `A` anticipated, `C` canceled/postponed), `IPO Price` @24 (4, Price(4)). On cancel/postpone both time and price are set to 0. Source quirk: the description of `IPO Price` mentions "6 whole number places followed by 4 decimal digits, padded with spaces", which is the pre-binary (pre-4.0) text-format wording; the field is a 4-byte integer with 4 implied decimals like other Price(4) fields. Also the table states "Stock Locate: always set to 0" yet the symbol is carried in the `Stock` field.

## LULD Auction Collar `J` (§1.2.7, pp.11–12), 35 bytes
`Stock` @11 (8), `Auction Collar Reference Price` @19 (4), `Upper Auction Collar Price` @23 (4), `Lower Auction Collar Price` @27 (4), `Auction Collar Extension` @31 (4, Integer: number of extensions to the reopening auction). Prices are Price(4).

## Operational Halt `h` (§1.2.8, p.12), 21 bytes
`Stock` @11 (8), `Market Code` @19 (1: `Q` Nasdaq, `B` BX, `X` PSX), `Operational Halt Action` @20 (1: `H` operationally halted on that market, `T` halt lifted, trading resumed). Specific to one market center; does not imply halting elsewhere.

Related: [nasdaq-totalview-itch](nasdaq-totalview-itch.md), [itch-message-catalog](itch-message-catalog.md), [itch-order-and-trade-messages](itch-order-and-trade-messages.md).
