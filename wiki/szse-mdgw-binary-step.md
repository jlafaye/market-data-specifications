---
type: protocol
tags: [szse, shenzhen, china, mdgw, binary, step, fast, level2]
sources: [raw/SZSE_Binary_Market_Data_Interface_Spec_v1.15.pdf, raw/SZSE_STEP_Market_Data_Interface_Spec_v1.16.pdf]
spec_version: "SZSE Binary market data interface Ver1.15 (2023-09, comm. version 1.02) and STEP market data interface Ver1.16 (2024-05)"
updated: 2026-12-11
---

# Shenzhen Stock Exchange market data interface: Binary and STEP/FAST

Sources: `raw/SZSE_Binary_Market_Data_Interface_Spec_v1.15.pdf` (40 pp) and `raw/SZSE_STEP_Market_Data_Interface_Spec_v1.16.pdf` (47 pp), **in Chinese** (translated here). Summary: [szse-mdgw-spec](sources/szse-mdgw-spec.md). Binary was read in detail (§1-5, partly §4.5 extension fields); STEP was read only for the header, version history, encoding and time types. The SZSE Binary **trading** interface (Ver1.32) and the data file exchange spec were downloaded as candidates but are not ingested (not market data). The SZSE multicast distribution protocol is a separate document, not in sources.

## Session (§2)
- The Binary interface supports **TCP and multicast**; TCP carries real-time and retransmission, multicast real-time only (separate doc). Communication version `1.02` goes in `DefaultApplVerID` of Logon.
- Two TCP services: real-time port (default **9129**) and retransmission port (default **9130**, only on the "network edition" gateway; the "on-site edition" uses one-way satellite with no retransmission). One TCP connection per port. No encryption.
- Flow control: if the VSS is too slow and the gateway backlog passes a threshold, the gateway disconnects immediately.
- Session messages: Logon `MsgType=1` (`SenderCompID`, `TargetCompID`, `HeartBtInt`, `Password`, `DefaultApplVerID`), Logout `2` (`SessionStatus` 0-10, 101, 102), Heartbeat `3` (BodyLength 0). Channel heartbeat `390095` every 3 s with `ChannelNo`, `ApplLastSeqNum`, `EndOfChannel`.

## Encoding (§4.2, §5)
- Header: `MsgType`, `BodyLength` only (no sequence number or time in the header). Trailer: `Checksum` = sum of bytes mod 256 over header and body.
- All integers **big-endian**; strings **UTF-8**, space-padded (contrast SSE: GBK). Types: `Price` Int64 N13(4), `Qty` Int64 N15(2), `Amt` Int64 N18(4), `SeqNum` Int64, `Boolean` uInt16, `Length` uInt32, `LocalTimeStamp` Int64 **`YYYYMMDDHHMMSSsss` (milliseconds)**, `LocalMktDate` uInt32 `YYYYMMDD`, `SecurityID` char[8], `CompID` char[20].
- Compatibility rules (§4.1): clients must ignore unknown channels, message types, `MDStreamID`s, trailing appended fields, new `MDEntryType`s and new `SecuritySwitchType`s.

## Channels and messages (§3, §4.4-4.5)
| Category | Channel | Messages |
|---|---|---|
| Market and security status | 1 | `390013` security status, `390019` market status |
| Announcements | 2 | `390012` (files, with `ChannelNo`, `RawDataFormat`) |
| SZSE index / volume stats | 10 | `309011`, `309111` snapshots; 11 = CNI index; 12 = fund real-time NAV (`309211`) |
| Continuous auction snapshots | `101x` stocks, `102x` funds, `103x` convertibles, `104x` warrants, `105x` options | `300111` snapshot (x = 0-9 split) |
| Continuous auction ticks | `201x`-`205x` | `300192` order, `300191` trade |
| Block / after-hours pricing | `300x`, `301x` | `300611`, `303711` snapshots |
| Bonds | `106x`/`107x` snapshots (`300211`), `206x`/`207x` ticks (`300292`/`300291`), `401x` quote/large-order ticks (`300392`/`300391`, `300492`/`300491`), `3021` distribution | |
| Integrated financial services | `400x` | `300592/300591`, `300792/300791` |
| HK stocks (Stock Connect) | `5001` | `306311` snapshot |
| Admin | n/a | `390094` resend, `390093` user-info report, `390090` snapshot channel statistics, `8` business reject |

- **Snapshots** (and security status) are published periodically and **cannot be retransmitted**. **Tick-by-tick data can be retransmitted**: each tick carries `ChannelNo` and `ApplSeqNum` (from 1, **continuous across orders and trades in a channel**); gaps trigger a `390094` resend request; each channel ends with an end-of-channel message.
- **Snapshot** `3xxx11`: header + `OrigTime` (**data generation time**, `LocalTimeStamp`), `ChannelNo`, `MDStreamID` (`010` stocks/funds, `040` options, `020` repo, `030` bond distribution, `410` bonds, `060/061` block trades, `370` after-hours pricing, `630` HK, `900` index, `910` volume stats, `920` CNI, `930` fund NAV), `SecurityID`, `SecurityIDSource`, `TradingPhaseCode` (two positions used; position 0: `S` start, `O` opening call auction, `T` continuous, `B` break, `C` closing call auction, `E` closed, `V` volatility interruption, `A` after-hours, etc., varying by business), `PrevClosePx`, `NumTrades`, `TotalVolumeTrade`, `TotalValueTrade`, extension fields with entry types such as bid/offer, last, open, close, high, low, weighted average (`9`), reference price (`xi`), ETF creation/redemption (`xw`/`xx`).
- **Order tick** (`300192`): `ChannelNo`, `ApplSeqNum`, `MDStreamID` (`011` cash continuous auction, `041` options, `051/052` negotiated, `071` securities lending, `021` repo, `411`-`417` bond streams), `SecurityID`, `SecurityIDSource`, `Price`, `OrderQty`, `Side` (`1` buy, `2` sell, `G` borrow, `F` lend), `TransactTime`, extension (order type etc.).
- **Trade tick** (`300191`): `ApplSeqNum`, `BidApplSeqNum`, `OfferApplSeqNum` (buy/sell order indexes, 0 = none), `SecurityID`, `LastPx`, `LastQty`, `ExecType` (`4` cancel, `F` trade), `TransactTime`. Cancels are therefore published as trade-stream records with `ExecType = 4`.

## STEP version (Ver1.16)
The STEP interface carries the same business content as FIX tag=value messages in a STEP layer wrapping a **FAST 1.1** encoded body (`95` RawDataLength, `96` RawData; reset the FAST dictionary before decoding each body; one STEP message can hold several FAST messages of a channel). Time types are text `YYYYMMDD-HH:MM:SS.sss` (milliseconds). Version history shows the interface designed 2013-2014 and extended to bonds (2021), HK Connect real-time quotes (2016), after-hours pricing, fund NAV (2023).

## Timestamps
Millisecond resolution throughout: `OrigTime` (snapshot generation time), `TransactTime` (order or trade time) as `YYYYMMDDHHMMSSsss` Int64 in Binary. No timestamp in the message header. Whether tick `TransactTime` carries the date or only the time-of-day follows the `LocalTimeStamp` definition (full date-time); time zone `TODO: not specified in sources`.

Related: [sse-mdgw-binary-step](sse-mdgw-binary-step.md), [timestamp-resolution-comparison](timestamp-resolution-comparison.md).
