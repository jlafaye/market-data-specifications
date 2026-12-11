---
type: comparison
tags: [timestamps, latency, itch, eobi, cme, opra]
sources: [raw/UTP_Data_Feed_Services_Specification_v4.1.pdf, raw/CTS_Pillar_Output_Specification_v2.11b.pdf, raw/Cboe_US_Equities_Options_Multicast_PITCH_Specification.pdf, raw/Cboe_Europe_RTS_Realtime_Feed_Specification.pdf, raw/SSE_IS120_BINARY_Interface_Spec_v0.63.pdf, raw/SZSE_Binary_Market_Data_Interface_Spec_v1.15.pdf, raw/NQTVITCHSpecification.pdf, raw/T7_EOBI_Manual_v.8.0.4.pdf, raw/OPRA_Pillar_Output_Specification.pdf, raw/cme-mdp-3-0-sbe-technical-headers.html, raw/cme-mdp-3-0-trade-summary.html]
spec_version: "ITCH 5.0; EOBI 8.0.4; OPRA 6.4c; CME MDP 3.0 (Confluence, 2024-2025)"
updated: 2026-12-10
---

# Timestamp resolution across feeds

| | Nasdaq ITCH 5.0 | Eurex EOBI 8.0 | CME MDP 3.0 | OPRA 6.4c |
|---|---|---|---|---|
| Resolution | ns | ns | ns | ns (4-byte ns part) |
| Width | 6 bytes | 8 bytes | uInt64 | 8 bytes = 4 s + 4 ns |
| Reference | since midnight (zone not stated) | UNIX epoch UTC | UNIX epoch UTC | UNIX epoch UTC |
| Per message? | yes, every message | per-message priority/transact times in body; packet header `TransactTime` (t9) | `TransactTime` (60) in event messages | **no**, only per block |
| Packet/block time | none in this spec | `TransactTime` in 32-byte packet header (t9, wire time) | `SendingTime` in packet header (gateway send time) | Block Timestamp (block processing completed) |
| Event (matching) time | the single timestamp | t7 priority/transaction time, unique per product; plus t3/t3n gateway-in, t5 matching-in | `TransactTime` = start of event processing, shared by the event | none |
| Stated accuracy | not stated | not stated | `SendingTime` "synced to a master clock to microsecond accuracy" (UDP) | not stated |

Pages: [nasdaq-totalview-itch](nasdaq-totalview-itch.md), [t7-timestamps](t7-timestamps.md), [eobi-datagram-and-data-types](eobi-datagram-and-data-types.md), [cme-mdp-3-0](cme-mdp-3-0.md), [opra-pillar](opra-pillar.md).

## Reading notes
- All four formats carry nanosecond-resolution fields, but **resolution is not accuracy**: only CME states one (microsecond, via master clock) and the text is on a single wiki page.
- OPRA is the coarsest in information: a consolidated feed with one block time and no event times; the nanosecond part is the processing time of the block at the processor, not an exchange timestamp. Participant event times are not forwarded.
- ITCH needs an external date; the others are self-contained.
- EOBI exposes the most pipeline stages (gateway-in, matching-in, priority, wire). CME exposes event start (`TransactTime`) and packet send time (`SendingTime`), so `SendingTime - TransactTime` approximates publication latency (derivation, not stated by the sources).
- CME per-entry times (e.g. `MDEntryTime`) and byte offsets are `TODO: not specified in sources` (child schema pages not read).

## Addendum: Cboe TRF BOE 2.0.40 (order entry / trade reporting, not a feed)
`DateTime` is 8 bytes, ns since the UNIX epoch UTC, little-endian, like CME and EOBI. But the spec says fields with microsecond precision carry a zero ns part on output ("only accurate to microseconds"), while `TransactionTime` (matching-engine event time) is labelled "nanosecond precision" in the same document; unresolved in the source. See [cboe-trf-boe-2](cboe-trf-boe-2.md).

## Addendum 2: Cboe PITCH, Cboe Europe tape, SSE, SZSE (added 2026-12-11)
| | Cboe US PITCH 2.41 (BZX, BYX, EDGX, EDGA) | Cboe Europe Aggregated Depth Feed 1.0.7 | SSE MDGW 0.63 (Binary) | SZSE Binary 1.15 |
|---|---|---|---|---|
| Resolution | ns (offset), s (anchor) | **microsecond** (ISO text) | **millisecond** | **millisecond** |
| Representation | `Time` message (seconds since ET midnight) + per-message 4-byte ns offset since last `Time`; epoch seconds in `Time`/`Time Reference` on BZX/EDGX | text `YYYY-MM-DD HH:MM:SS.ffffff` | uint64 `YYYYMMDDHHmmSSsss`; `HHMMSSsss` (uint32) in body | Int64 `YYYYMMDDHHMMSSsss` in body |
| Per message | yes (offset) | yes (update/trading/publication time) | header `SendingTime` (exchange time); body `LastUpdateTime`/`TransactTime` | body `OrigTime`/`TransactTime`; no header time |
| Packet/frame time | none (frame has `Hdr Sequence` only) | `Publication Date and Time` per record | `SendingTime` | none |
| Time zone | Eastern (anchor), epoch UTC where present | not stated | exchange time, zone not stated | not stated |
| Byte order | little-endian | n/a (text) | big-endian | big-endian |

Notes: the Europe tape was changed from nanoseconds to microseconds in its v1.0.4. PITCH on BYX/EDGA is not documented with an epoch anchor in the pages read. Chinese feeds publish milliseconds, three orders below the other binary feeds. Pages: [cboe-us-multicast-pitch](cboe-us-multicast-pitch.md), [cboe-europe-aggregated-depth-feed](cboe-europe-aggregated-depth-feed.md), [sse-mdgw-binary-step](sse-mdgw-binary-step.md), [szse-mdgw-binary-step](szse-mdgw-binary-step.md).

## Addendum 3: US SIP feeds (added 2026-12-11)
| | UTP SIP 4.1 (UTDF/UQDF) | CTA SIP 2.11b (CTS/CQS) |
|---|---|---|
| Resolution | ns | ns |
| Representation | `long`, nanoseconds since the UNIX epoch (`sipTime`, `timestamp1`, `timestamp2`) | pair of 4-byte integers: seconds since epoch + nanosecond part (`Timestamp 1`, `Timestamp 2`, `SIP Block Timestamp`) |
| Per message | `sipTime` (SIP output time), `timestamp1` (participant time), `timestamp2` (FINRA time, trades) | `Timestamp 1` in every message header; `Timestamp 2` in trades |
| Block/packet time | none (MoldUDP64 framing, not in sources) | `SIP Block Timestamp`, 8 bytes, in the 20-byte block header |
| Stated accuracy | exchange clocks within 100 microseconds or better | same, and "sub-microsecond precision" for the SIP clock sync |
| Byte order | big-endian | big-endian |
The SIP timestamps combine an exchange publication time (`timestamp1` / `Timestamp 1`) with the SIP's own processing time, so SIP latency is `sipTime - timestamp1` (UTP) or `SIP Block Timestamp - Timestamp 1` (CTA); derivation, not stated by the sources. Pages: [utp-sip-data-feed](utp-sip-data-feed.md), [cta-sip-cts-cqs-pillar](cta-sip-cts-cqs-pillar.md).
