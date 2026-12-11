---
type: protocol
tags: [cboe, boe, trf, apa, trade-reporting, order-entry, europe]
sources: [raw/BATS_Europe_TRF_BOE2_Specification.pdf]
spec_version: "Cboe Titanium Europe TRF Binary Order Entry Specification v2.0.40, 2026-03-13"
updated: 2026-12-10
---

# Cboe Europe TRF Binary Order Entry (TRF BOE) v2

Source: `raw/BATS_Europe_TRF_BOE2_Specification.pdf` (79 pp). Summary: [cboe-trf-boe-2-spec](sources/cboe-trf-boe-2-spec.md).

**Scope note:** this is a *participant-to-exchange* TCP protocol for **post-trade reporting** (Trade Reporting Facility / APA, and quotes for the SI service), not a market data feed. It matters for market data because reported trades are published on Cboe's PITCH multicast as off-book trades (the `TradeID` in Trade Capture Confirm "are present in the PITCH Off-Book Trade messages", §4.2.3 p.29). PITCH itself is not in the sources.

## Session layer (§2, pp.10-11)
- TCP, one connection per username + `SessionSubID`; **little-endian** (not network order) (§1.1).
- Message header (10 bytes): `StartOfMessage` 2 (`0xBA 0xBA`), `MessageLength` 2 (excludes the 2 start bytes), `MessageType` 1, `MatchingUnit` 1, `SequenceNumber` 4.
- Inbound (participant to Cboe) application messages are sequenced across one stream (participant may send 0, though Cboe recommends sequence numbers); a forward gap is ignored, a backward gap or duplicate forces Logout and disconnect. Outbound messages are sequenced **per matching unit** (units match PITCH units, but sequence numbers do not).
- Reconnect: Login Request V2 carries last received sequence per unit (Unit Sequences parameter group `0x80`); Cboe replays missed messages then sends Replay Complete; orders are rejected during replay; unsequenced messages are not replayed.
- Heartbeats after 1 s of silence per direction; Cboe drops the connection after 5 s with no inbound data. No sequence reset operation (workaround via `NoUnspecifiedUnitReplay` + `NumberOfUnits` = 0, §2.3).
- Flow control (§1.8.1, effective 2024-06-03 on TRF and SIS): 64 messages in flight per order handler to matching engine; the handler stops reading the TCP socket above 1,024 unacknowledged messages and resumes below 960.

## Messages (§9, p.74)
| Dir | Name | Type | Sequenced |
|---|---|---|---|
| P to C | Login Request V2 | `0x37` | no |
| P to C | Logout Request | `0x02` | no |
| P to C | Client Heartbeat | `0x03` | no |
| P to C | Trade Capture Report V2 | `0x3C` | yes |
| P to C | Quote V2 | `0x3D` | yes |
| P to C | Quote Cancel V2 | `0x3E` | yes |
| C to P | Login Response V2 | `0x24` | no |
| C to P | Logout | `0x08` | no |
| C to P | Server Heartbeat | `0x09` | no |
| C to P | Replay Complete | `0x13` | no |
| C to P | Trade Capture Report Accept (Acknowledgment) V2 | `0x30` | yes |
| C to P | Trade Capture Report Reject V2 | `0x31` | no |
| C to P | Trade Capture Report Confirm V2 | `0x32` | yes |
| C to P | Trade Capture Report Decline V2 | `0x33` | yes |
| C to P | Quote Status V2 | `0x3F` | yes |
| C to P | Quote Reject V2 | `0x40` | yes |

Trade Capture Report V2 fixed part (§4.1.1 p.21): header 10, `TradeReportID` @10 (20, Text, day-unique per port, no comma/semicolon/pipe), `LastShares` @30 (4), `LastPx` @34 (8, Trade Price), `NumberOfTradeCaptureReportBitfields` @42 (1), bitfields, `NoSides` (1; 1 or 2), then per side `Side` (1: `1` Buy, `2` Sell, `8` Cross), `Capacity` (1: `A` agency, `P` principal, `R` riskless principal), `PartyID` (4 alpha), `Account` (16), `PartyRole` (1: `2` EnteringFirm per the field text; the worked example uses `1`, ExecutingFirm, an inconsistency in the source). Optional fields follow in bitfield order, lowest bit first (§1.4).
Trade Capture Confirm V2 (`0x32`, §4.2.3): `TransactionTime` @10 (8), `TradeReportID` @18 (20), `TradeReportRefID` @38 (20), `TradeID` @58 (8; unique at least 7 calendar days), `LastShares` @66 (4), `LastPx` @70 (8), `ContraBroker` @78 (4), `ReservedInternal` @82, `NumberOfReturnBitfields` @83, bitfields, `NoSides`...

## Data types (§1.3 p.5)
Binary (LE unsigned), Signed Binary, **Binary Price** (8 bytes signed, 6 implied decimals), Short Binary Price (4 bytes, 6 decimals), **Trade Price** (8 bytes, **7** implied decimals, used for `LastPx`), Signed Binary Fee (8 bytes, 5 decimals), Alpha / Alphanumeric / Text (ASCII, NUL right-padded), **DateTime** (8 bytes), Date (4 bytes, YYYYMMDD integer).

## Timestamps
- `DateTime`: nanoseconds since the UNIX epoch, UTC, little-endian. "For fields with microsecond precision or less, the nanoseconds portion is currently ignored and treated as 0 ... on input, and will always be set to 0 by Cboe in outgoing messages" (§1.3). Example: `1,294,909,373,757,324,000` = 2011-01-13 09:02:53.757324 UTC.
- Fields: `TransactionTime` on return messages = "the time the event occurred in the Cboe matching engine (not the time the message was sent). Nanosecond precision" (§4.2); `TradeTime` (optional input; defaults to receipt time; time the trade was arranged); `ReportTime` (time a deferred report is auto-published, "nanosecond precision"); `ExpireTime`, `SettlementDate` (DateTime).
- **Flag:** the data type text says outgoing nanoseconds are always 0 for fields of microsecond precision, while individual fields are labelled "Nanosecond precision". Which fields are truly ns-populated is `TODO: not specified in sources` (revision 2.0.36 of 2025-12-04 "Revised Description of DateTime").

## Trade type flags (§1.5-1.7)
`TransactionCategory` `P` regular, `D` dark, `O` portfolio+benchmark+contingent combination, `Y` Exchange for Physicals and `Z` package (RTS 2 non-equity); `SecondaryTrdType`/`TertiaryTrdType`: `64` BENC, `50` PORT, `65` CONT, `61` GIVE, `67` CLSE (BENC and CLSE mutually exclusive). `MatchType`: `1` off-exchange, `3` on-exchange, `9` Systematic Internaliser (`LastMkt` MIC supplied; mandatory for non-SI firms under FCA DRR / ESMA DPE). Third-country venue MIC via `LastMkt` on EU APA; EU/EU-equivalent MICs rejected. `VenueType` `O` off book (example); `PriceFormation`: `P` plain vanilla, `J` TNCP, `N` price pending; `OrderCategory` `0`/`3` (negotiated waiver); `TradePublishIndicator` `1` publish.

## Reason codes (§8 p.73)
`A` Admin, `D` Duplicate Identifier, `Y` Symbol Not Supported, `Z` Unforeseen Reason, `m` Market Access Risk Limit Exceeded. Unknown codes must be ignored.

Not ingested in detail: Login Response/Logout/Replay Complete field tables, Quote V2 / Quote Cancel V2 / Quote Status / Reject tables, per-message input and return bitfield maps (§5-6, pp.36-63), the full optional-field list (§7, pp.64-72) and port attributes (§10, pp.75-77).

Related: [timestamp-resolution-comparison](timestamp-resolution-comparison.md), [opra-pillar](opra-pillar.md).
