---
type: enum
tags: [nasdaq, itch, codes]
sources: [raw/NQTVITCHSpecification.pdf]
spec_version: "TotalView-ITCH 5.0"
updated: 2026-12-10
---

# ITCH 5.0 code tables (appendices B–E and inline enums)

Source: `raw/NQTVITCHSpecification.pdf`, doc pp.31–35. Message layouts: [itch-system-and-stock-messages](itch-system-and-stock-messages.md), [itch-order-and-trade-messages](itch-order-and-trade-messages.md).

## Symbology (Appendix B)
Nasdaq symbols max **8 characters**. Common stock root symbols are 1–4 chars with optional 5th/6th suffix characters; a `.` delimiter may separate root and suffix (e.g. `XXXX.A`). Subordinate securities on Nasdaq/BX get a 5-character symbol whose last character conveys class/type. For suffix lists the spec points to the Nasdaq Trader "Ticker Symbol Convention" page (not included).

## Trading Action reason codes (Appendix C; 4-byte Alpha, right-padded)
Halt codes: `T1` News pending; `T2` News disseminated; `T5` Single security trading pause in effect; `T6` Regulatory halt, extraordinary market activity; `T8` Halt ETF; `T12` Halted for information requested by listing market; `H4` Non-compliance; `H9` Filings not current; `H10` SEC trading suspension; `H11` Regulatory concern; `O1` Operations halt, contact Market Operations; `LUDP` Volatility trading pause; `LUDS` Volatility trading pause, straddle condition; `MWC1`/`MWC2`/`MWC3` Market-wide circuit breaker halt level 1/2/3; `MWC0` MWCB halt carried over from previous day; `IPO1` IPO issue not yet trading; `M1` Corporate action; `M2` Quotation not available.
Resumption codes: `T3` News and resumption times; `T7` Single security trading pause / quotation-only period; `R4` Qualifications issues reviewed/resolved; `R9` Filing requirements satisfied/resolved; `C3` Issuer news not forthcoming; `C4` Qualifications halt ended, maintenance requirements met; `C9` Qualifications halt concluded, filings met; `C11` Trade halt concluded by other regulatory authority; `MWCQ` MWCB resumption; `R1` New issue available; `R2` Issue available; `IPOQ` IPO security released for quotation (Nasdaq securities only); `IPOE` IPO positioning window extension (Nasdaq only). Space = reason not available.
Note: `T3` and `T7` appear in both the halt list and the resumption list in the PDF layout.

## Stock Trading Action `Trading State`
`H` halted, `P` paused (Nasdaq-listed only), `Q` quotation only, `T` trading. Removed historically: `R`, `V` (Volatility Guard).

## System Event Codes
`O` Start of Messages, `S` Start of System hours, `Q` Start of Market hours, `M` End of Market hours, `E` End of System hours, `C` End of Messages. Historical (ITCH 3.0 log, no longer in the main table): `A` emergency market condition halt, `R` EMC quote-only period, `B` EMC resumption; Cross Type `E` for EMC cross.

## Market Category (Stock Directory)
`Q` Nasdaq Global Select, `G` Nasdaq Global, `S` Nasdaq Capital Market; non-Nasdaq-listed: `N` NYSE, `A` NYSE American, `P` NYSE Arca, `Z` BATS Z, `V` IEX; space not available.

## Financial Status Indicator (Nasdaq-listed)
`D` Deficient, `E` Delinquent, `Q` Bankrupt, `S` Suspended, `G` Deficient and Bankrupt, `H` Deficient and Delinquent, `J` Delinquent and Bankrupt, `K` Deficient, Delinquent and Bankrupt, `C` Creations/Redemptions suspended (ETP), `N` Normal. Space for non-Nasdaq-listed.

## Issue Classification (Appendix D, 1 byte)
`A` American Depositary Share, `B` Bond, `C` Common Stock, `F` Depository Receipt, `I` 144A, `L` Limited Partnership, `N` Notes, `O` Ordinary Share, `P` Preferred Stock, `Q` Other Securities, `R` Right, `S` Shares of Beneficial Interest, `T` Convertible Debenture, `U` Unit, `V` Units/Beneficial Interest, `W` Warrant.

## Issue Sub-Type (Appendix E, 2 bytes)
`A` Preferred Trust Securities; `AI` Alpha Index ETNs; `B` Index Based Derivative; `C` Common Shares; `CB` Commodity Based Trust Shares; `CF` Commodity Futures Trust Shares; `CL` Commodity-Linked Securities; `CM` Commodity Index Trust Shares; `CO` Collateralized Mortgage Obligation; `CT` Currency Trust Shares; `CU` Commodity-Currency-Linked Securities; `CW` Currency Warrants; `D` Global Depositary Shares; `E` ETF-Portfolio Depositary Receipt; `EG` Equity GoldShares; `EI` ETN Equity Index-Linked; `EM` NextShares Exchange Traded Managed Fund (prices stated in proxy price); `EN` Exchange Traded Notes; `EU` Equity Units; `F` HOLDRS; `FI` ETN Fixed Income-Linked; `FL` ETN Futures-Linked; `G` Global Shares; `I` ETF-Index Fund Shares; `IR` Interest Rate; `IW` Index Warrant; `IX` Index-Linked Exchangeable Notes; `J` Corporate Backed Trust Security; `L` Contingent Litigation Right; `LL` LLC; `M` Equity-Based Derivative; `MF` Managed Fund Shares; `ML` ETN Multi-Factor Index-Linked; `MT` Managed Trust Securities; `N` NY Registry Shares; `O` Open Ended Mutual Fund; `P` Privately Held Security; `PP` Poison Pill; `PU` Partnership Units; `Q` Closed-End Funds; `R` Reg-S; `RC` Commodity-Redeemable Commodity-Linked; `RF` ETN Redeemable Futures-Linked; `RT` REIT; `RU` Commodity-Redeemable Currency-Linked; `S` SEED; `SC` Spot Rate Closing; `SI` Spot Rate Intraday; `T` Tracking Stock; `TC` Trust Certificates; `TU` Trust Units; `U` Portal; `V` Contingent Value Right; `W` Trust Issued Receipts; `WC` World Currency Option; `X` Trust; `Y` Other; `Z` Not Applicable.

## Other enums (inline)
Buy/Sell `B`/`S`; Printable `Y`/`N`; Cross Type (Q) `O`,`C`,`H`; Cross Type (NOII) `O`,`C`,`H`,`A`; Imbalance Direction `B`,`S`,`N`,`O`,`P`; RPII Interest Flag `B`,`S`,`A`,`N`. Details in [itch-order-and-trade-messages](itch-order-and-trade-messages.md).
