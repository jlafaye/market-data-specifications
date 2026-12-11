---
type: protocol
tags: [sse, shanghai, china, mdgw, binary, step, level2]
sources: [raw/SSE_IS120_BINARY_Interface_Spec_v0.63.pdf, raw/SSE_IS120_STEP_Interface_Spec_v0.63.pdf]
spec_version: "SSE IS120 Market Data Gateway BINARY v0.63 (2026-09) and STEP v0.63 (2026-07)"
updated: 2026-12-11
---

# Shanghai Stock Exchange market data gateway (IS120 MDGW): BINARY and STEP

Sources: `raw/SSE_IS120_BINARY_Interface_Spec_v0.63.pdf` (41 pp) and `raw/SSE_IS120_STEP_Interface_Spec_v0.63.pdf` (37 pp), both **in Chinese** (translated here). Summary: [sse-mdgw-spec](sources/sse-mdgw-spec.md). The two volumes are one specification in two encodings: "terms and message content correspond" (BINARY §1). BINARY was read in detail (§1-2.5.4); STEP was read only for the header, session and message list (its application messages mirror BINARY with FIX tags). Sections 3 (files received through the gateway) and 4 (forwarded data) were not ingested.

## Session model (BINARY §2.1, pp.2-5)
- TCP, **streaming**; the vendor system (VSS) connects to the market data gateway (MDGW) and must log in first (`S001` Logon, answered by `S001`; failure returns `S002` Logout, then VSS closes). Participants receiving tick-by-tick data must log in **before 08:30**. No encryption (security is the access network's job).
- Heartbeat `S003` (BodyLength 0) when idle, interval negotiated via `HeartBtInt` in Logon (seconds, > 0); no data for 2 intervals means the session is considered abnormal. Logout is confirmed by an echoed Logout, timeout about 5 s. MDGW also closes on: no login within about 5 s, unprocessed backlog above a threshold, upstream failure.
- Each side keeps `(NxtIn, NxtOut)` sequence numbers from 1 per session; every login is an independent session.

## BINARY encoding (§2.2, pp.5-7)
- Message = header + body + trailer, **max 8 KB**; all numbers **big-endian**; strings `char[x]` right-padded with spaces, **GBK**. Types: `uint`/`int`, `Nx(y)` = max x digits of which the last y are decimals.
- **Header:** `MsgType` char[4], `SendingTime` uint64 formatted `YYYYMMDDHHmmSSsss` (decimal digits, **millisecond** resolution), `MsgSeqNum` uint64, `BodyLength` uint32. For market status, snapshot and tick messages `SendingTime` is **exchange time** (since v0.41, 2020-05-20).
- **Trailer:** `CheckSum` uint32 over header + body.

## STEP encoding (STEP §2.2)
FIX-style tag=value (`8` BeginString `FIXT.1.1`, `9` BodyLength, `35` MsgType, `49`/`56` CompIDs, `34` MsgSeqNum, `52` `SendingTime` = `YYYYMMDD-HH:mm:SS.sss` (milliseconds, exchange time for market data), `347` MessageEncoding = GBK, `10` CheckSum 3 digits mod 256). MsgTypes: `A` Logon, `5` Logout, `0` Heartbeat, `1` Test Request, `2` Resend Request, `3` Reject, `4` Sequence Reset, `UA001` channel heartbeat, `UA002` resend, `h` market status, `W` snapshot, `UB001` tick-by-tick.

## BINARY message types
| MsgType | Name | Notes |
|---|---|---|
| `S001` / `S002` / `S003` | Logon / Logout / Heartbeat | Logon: `SenderCompID` char[32], `TargetCompID` char[32], `HeartBtInt` uint16, `ApplVerID` char[8] (`mm.nn`). Logout: `SessionStatus` uint32 (0 normal, 1-999 recoverable, 1000-9999 severe, consider switching server), `Text` char[256] |
| `P001` | Channel heartbeat | every 3 s for tick channels (can be later if busy): `SecurityType`, `ChannelNO` (100 = non-matched bond ticks), `ApplLastSeqNum` uint64, `EndOfChannel` `Y`/`N` |
| `P002` | Resend request/response | `ChannelNO`, `ResendType` 1, `ApplBegSeqNum`, `ApplEndSeqNum` (0 = up to latest), `ResendStatus` (1 done, 2 partial, 3 no permission, 4 unavailable, 5 in progress, 99 other), `RejectText` char[32]; one gap in flight at a time; request at most about 200 records; do not poll |
| `M101` | Market status | periodic and on change: `SecurityType`, `TradSesMode` (1 test, 2 simulation, 3 production), `TradingSessionID` char[8] (positional flags, e.g. for type 1/12: `S` start, `T` trading, `E` closed, then end-of-opening-auction and end-of-feed flags), `TotNoRelatedSym` uint32 |
| `M102` | Snapshot | periodic full snapshots plus incremental snapshots on change; snapshots are independent (replace, no need to distinguish full/incremental); **not retransmittable** |
| `M201` | Tick-by-tick | order and trade ticks in one stream per channel; **retransmittable** |

`SecurityType`: 1 stocks/funds/indices/bond distribution, 2 derivatives (options), 3 integrated business (treasury pre-issue, after-hours fixed price), 12 bonds (matched trades), 13 bonds (non-matched), 14 external-source quote (IOPV).

### Snapshot `M102` (§2.5.3)
Fixed part: `SecurityType` uint8, `TradSesMode` uint8, `TradeDate` uint32 (`YYYYMMDD`), `LastUpdateTime` uint32 **`HHMMSSsss`** (milliseconds), `MDStreamID` char[5], `SecurityID` char[8], `Symbol` char[8], `PreClosePx` uint64 N13(5), `TotalVolumeTraded` uint64, `NumTrades` uint64, `TotalValueTraded` uint64 N16(2), `TradingPhaseCode` char[8] (positional flags; e.g. stocks: `S` start, `C` opening call auction, `T` continuous, `E` closed, `P` suspended, `M` recoverable circuit-breaker auction, `N` non-recoverable, `U` closing call auction; further bits for tradable / listed / accepting orders), `ExtendFields`. Entry group `NoMDEntries` of `MDEntryType` (`0` bid, `1` offer, `2` last, `4` open, `5` close, `7` high, `8` low, `9` average, `v` IOPV, `w` previous IOPV, `x` dynamic reference price and virtual matched quantity (options), `z1` prior settlement, `z2` open interest, `z3` prior average), `MDEntryPx` N13(5), `MDEntrySize` N12, `MDEntryPositionNo` (0-based level, five levels). `MDStreamID`: `MD001` index, `MD002` stocks, `MD003` bond distribution, `MD004` funds incl. REITs, `MD301` options, `MD101` treasury pre-issue, `MD102` after-hours fixed price, `MD201` bond matched snapshot, `MD210` bond non-matched snapshot, `MD211`-`MD217` bond tick streams, `MDE01` IOPV. During call auctions the bid/offer prices both carry the virtual opening reference price, level 1 sizes are virtual matched quantity, level 2 sizes are unmatched.
Units: prices in CNY (USD for B shares), repo price = rate in %; quantities in shares (stocks), units (funds/REITs), 1,000 face value (bonds), contracts (options).

### Tick-by-tick `M201` (§2.5.4)
Header fields: `SecurityType` (only `13` listed in this edition, i.e. non-matched bond trading), `ChannelNO` (100), `ApplSeqNum` uint64 N18 (from 1, **shared by orders and trades in a channel**; detect loss by gaps, ignore if <= max seen), `MDStreamID`, `SecurityID`, `TransactTime` uint32 `HHMMSSsss`, `ExecType` (orders: `0` new, `4` delete; trades: `F`), `Price` N13(5), `OrderQty` N15(3), `ExtendFields` (orders: `Side` 1/2, `QuoteID` char[18], `MemberID`, `TraderCode`, `FullAmountTrade`, `SettlType`, ...). **TODO: not specified in sources:** how SSE stock order-by-order data is delivered; this edition's `M201` covers non-matched bond ticks only.

## Timestamps
Millisecond everywhere in this spec: header `SendingTime` (`YYYYMMDDHHmmSSsss` as uint64 in BINARY, text `YYYYMMDD-HH:mm:SS.sss` in STEP), `LastUpdateTime` and `TransactTime` (`HHMMSSsss`). Time zone: exchange (Beijing) time implied by "exchange time"; `TODO: not specified in sources` for an explicit zone.

## Version highlights (BINARY revision table, pp.i-ii)
0.63 (2026-09-18) clarified `M101` field meaning when the integrated market has no opening-auction products; 0.62 removed IOPV from the auction matching feed; 0.61 added fixed-income (non-matched) tick feeds and removed the old fixed-income text files, added `products_yyyymmdd.xml` and bond participant/trader files; 0.41 `SendingTime` became exchange time; 0.30 price precision change and `NumTrades` added.

Related: [szse-mdgw-binary-step](szse-mdgw-binary-step.md), [timestamp-resolution-comparison](timestamp-resolution-comparison.md).
