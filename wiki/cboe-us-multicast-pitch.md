---
type: protocol
tags: [cboe, pitch, us-equities, bzx, byx, edgx, edga, bats, directedge, multicast]
sources: [raw/Cboe_US_Equities_Options_Multicast_PITCH_Specification.pdf]
spec_version: "Cboe Titanium U.S. Equities/Options Multicast PITCH Specification v2.41.87, 2026-11-10"
updated: 2026-12-11
---

# Cboe US Multicast PITCH 2.X (BZX, BYX, EDGX, EDGA + options)

Source: `raw/Cboe_US_Equities_Options_Multicast_PITCH_Specification.pdf` (118 pp). Summary: [cboe-us-multicast-pitch-spec](sources/cboe-us-multicast-pitch-spec.md). One specification covers all Cboe US equity exchanges and four options exchanges.

| Name you used | Exchange | Feed IDs (Gig A/B, WAN C/D, secondary E) |
|---|---|---|
| BATS | BZX Exchange (Cboe BZX) | `ZA` `ZB` `ZC` `ZD` `ZE` |
| BATSY | BYX Exchange | `YA` `YB` `YC` `YD` `YE` |
| DirectEdge X | EDGX Exchange | `XA` `XB` `XC` `XD` `XE` |
| DirectEdge Y | EDGA Exchange | `AA` `AB` `AC` `AD` `AE` |

(Mapping of the legacy names to exchanges is my own: BATS = BZX, BATSY = BYX, DirectEdge X/Y = EDGX/EDGA. The spec uses only the exchange names.) The same spec also covers BZX Options (`OA`-`OE`), Cboe Options C1 (`CA`-`CE`), C2 (`WA`-`WE`) and EDGX Options (`EA`-`EE`); options-only content is mentioned only where it differs. Per-exchange address/unit tables (pp.64-100) and the Options Trade Condition Codes (p.101) were not ingested.

## Delivery (pp.7-12)
- UDP multicast, order-level full depth of **visible** orders, anonymous (no member identity); not for order entry (FIX is used for that).
- Symbols are split into **units** by a published alphabetical distribution (fixed intraday). Sequence numbers start at 1 each day per unit, +1 per sequenced message, roll over from 4,294,967,295 to **1** (0 means un-sequenced).
- Redundant feeds: A/B (Gig-shaped, primary data centre), C/D (WAN-shaped), E (secondary data centre, extra latency for co-located users). Content identical across feeds but **framing is not**, so arbitrate by message sequence number, not by frame.
- **Gap Request Proxy** (TCP): login, request unit/sequence/count; replays go out on separate gap multicast ranges; limits on count, frequency (1 s and 1 min) and age; overlapping requests are merged (union).
- **Spin Server** (TCP, per unit): `Spin Image Available` messages carry the latest applied sequence; `Spin Request` for one of the last ten; spin contains Time, Add Order, Trading Status, Auction Update (BZX), Retail Price Improvement (BYX, EDGX); buffer multicast during the spin, apply after `Spin Finished`. One spin at a time.
- 23x5 mode: BZX/EDGX Equities feed starts Sunday about 14:35 ET and stops Friday about 20:05 ET with a daily restart 20:05-20:25 ET when sequences reset (the order books are cleared first with Delete Order messages) (pp.8, spec text; a later search snippet mentioned a different start time effective 2026-11-02, not confirmed in the pages read).

## Framing and types (pp.13-15)
- **Sequenced Unit Header** (8 bytes, little-endian): `Hdr Length` @0 (2, whole block incl. header), `Hdr Count` @2 (1), `Hdr Unit` @3 (1), `Hdr Sequence` @4 (4, sequence of the first message; later ones implied +1). Count 0 = heartbeat (sent after 1 s of silence; sequence = next sequenced message on real-time channels, 0 on gap channels and off-hours).
- One UDP frame holds only one header and does not span frames; TCP (GRP/spin) streams may.
- Each message starts with `Length` (1) and `Message Type` (1). Cboe may append fields to messages and add types: decoders must tolerate longer messages and unknown types.
- Types: Binary = unsigned little-endian; **Binary Long Price** 8 bytes, 4 implied decimals; **Binary Short Price** 2 bytes, 2 implied decimals; Binary Date 4 bytes YYYYMMDD; Multiplier 4 bytes, 1 implied decimal; Printable ASCII/Alphanumeric left-justified space-padded; bit fields.
- Execution Id first character (base-36, 9 chars): `0` internal match, `1` local-book match (BZX/EDGX), `C` auction fill, `M` Cboe Market Close, `P` periodic auction trade (BYX), `R` routed.

## Timestamps
Resolution is **nanoseconds**, but absolute time is split across messages:
- `Time` (0x20) message: `Time` @2 (4) = whole seconds since start of the current **Eastern Time** calendar day (wall-clock seconds; ambiguous on DST change days: on spring-forward values 7200-10799 never occur, on fall-back 3600-7199 occur twice); on **C1 Options and BZX/EDGX Equities only** also `Epoch Time` @6 (4) = whole seconds since the UNIX epoch UTC (message length 10 instead of 6). A Time message is sent only for seconds in which an event occurs.
- Every other message carries `Time offset` @2 (4, "Time Offset" type) = **nanoseconds since the last Time message of that unit**; to build a full timestamp, add it to the last `Time` seconds. Example in the spec: nano time 1,737,580,407,123,456,789 = 2025-01-22 09:13:27.123456789 gives offset 123,456,789.
- `Time Reference` (0xB1, C1 Options and BZX/EDGX Equities only): `Midnight Reference` @2 (4) = epoch seconds of Midnight ET, plus `Time`, `Time Offset`, `Trade Date` (Binary Date); sent at startup and across midnight (a trading day can span two calendar days). Included in spin responses.
- BYX and EDGA equities therefore carry seconds-of-day ET without an epoch anchor in the messages described; `TODO: not specified in sources` read for how those feeds anchor the date (the Trade Date is in `Time Reference`, which is listed for BZX/EDGX only).
- Time offset is 4 bytes, so it covers up to about 4.29 s between Time messages.

## Messages (type codes, p.48; layouts pp.19-37)
`0xB1` Time Reference, `0x20` Time (6/10), `0x97` Unit Clear (6; equities at daily startup and failover), `0xBC/0xBD` Transaction Begin/End (options), `0x21` Add Order long (34), `0x22` short (26), `0x2F` expanded (36), `0x23` Order Executed (26 equities), `0x24` Order Executed at Price/Size (38 equities), `0x25/0x26` Reduce Size long/short (18/16), `0x27/0x28` Modify Order long/short (27/19), `0x29` Delete Order (14), `0x2A/0x2B/0x30` Trade long/short/expanded (41/33/43 equities), `0x2C` Trade Break (14), `0x2D` End of Session (6), `0x2E` Symbol Mapping (options), `0x31` Trading Status (18), `0xD2` Width Update (options), `0x95` Auction Update (47), `0xD1` Options Auction Update, `0x96` Auction Summary (27), `0xAD/0xAE/0xAF` Auction Notification/Cancel/Trade (options), `0x98` Retail Price Improvement (15), `0x9D` SOQ Strike Range Update, `0x9E` Constituent Symbol Mapping (C1).

### Book messages
- **Add Order**: long (0x21, 34 bytes): `Order Id` @6 (8, day-specific), `Side Indicator` @14 (`B`/`S`), `Quantity` @15 (4), `Symbol` @19 (6), `Price` @25 (8, Long Price), `Add Flags` @33 (1; bit 3 AON, options only). Short (0x22, 26 bytes): 2-byte `Quantity` @15, `Symbol` @17, 2-byte Short `Price` @23, `Add Flags` @25. Expanded (0x2F, ISRA large symbols): 8-byte `Symbol` @19, `Price` @27, `Add Flags` @35, then `ParticipantID` @36 (4; MPID, or `RTAL` for retail-specified orders), `Customer Indicator` @40 (1; options, `R` = Retail Priority on EDGX equities), `Client ID` @41 (4, options), 5 reserved options bytes; total 41 bytes for equities, 50 for options. The page's table title for the trailing fields is not explicit, so the placement of `ParticipantID` on the expanded form is inferred from the offsets.
- **Order Executed** (0x23): `Order Id` @6 (8), `Executed Quantity` @14 (4), `Execution Id` @18 (8), (options only `Trade Condition` @26). Execution at the order's current limit price.
- **Order Executed at Price/Size** (0x24): adds `Remaining Quantity` @18 (4), `Execution Id` @22, `Price` @30 (8); used when price differs from the booked price or the executed quantity exceeds the displayed size (hidden portions); remaining 0 means remove the order.
- **Reduce Size** (0x25/0x26): `Canceled Quantity` @14 (4 or 2). **Modify Order** (0x27/0x28): new `Quantity`, `Price`, `Modify Flags` (bit 0 Display, bit 1 Maintain Priority; "no-op" modifies still lose priority). Effects are cumulative; size 0 = dead order.
- **Delete Order** (0x29): `Order Id`; an order deleted may later return under another Add Order.
- **Trade** (0x2A/B, 0x30): executions of **non-displayed** orders and routed executions: obfuscated `Order Id` (opt-out available for own orders), `Side Indicator` always `B`, incremental `Quantity`, `Symbol`, `Price`, `Execution Id`. Trade messages do not alter the book. Full execution view = Order Executed + Trade. **Trade Break** (0x2C) references an `Execution Id`.
- **Trading Status** (0x31, equities): `Symbol` @6 (8), `Trading Status` @14: `A` accepting orders for queuing, `E` early trading (BYX, BZX, EDGA), `H` halted, `L` late/post-market, `O` overnight (EDGX only), `P` pre-market, `Q` quote-only (Cboe listings), `S` suspended, `T` trading; several values marked effective 2027-02-01. `Reg SHO Action` @15: `0`/`1`. Status `S` is implied at startup.

### Auctions and RPI (equities)
- **Auction Update** (0x95, BZX and BYX): `Stock Symbol` @6 (8), `Auction Type` @14 (BZX: `O` opening, `C` closing, `H` halt, `I` IPO, `M` Cboe Market Close; BYX: `P` periodic), `Reference Price` @15 (8), `Buy Shares` @23 (4), `Sell Shares` @27 (4), `Indicative Price` @31 (8), `Auction Only Price` @39 (8). BYX sends it at a random time within the period and fills Indicative/Auction Only price with zero. Cadence on BZX: every 5 s from 8:00 for opening, every 5 s 15:00-15:59 then every 1 s to 16:00 for closing, every 5 s in halt/IPO quote-only.
- **Auction Summary** (0x96): `Auction Type`, `Price` @15 (8), `Shares/Contracts` @23 (4); official Cboe opening/closing/IPO price on BZX; periodic auction result on BYX.
- **Retail Price Improvement** (0x98, BYX and EDGX): `Symbol` @6 (8), `Retail Price Improvement` @14: `B`, `S`, `A` (both), `N` (none); no price or size.

Related: [order-book-reconstruction](order-book-reconstruction.md), [timestamp-resolution-comparison](timestamp-resolution-comparison.md), [cboe-trf-boe-2](cboe-trf-boe-2.md), [cboe-europe-aggregated-depth-feed](cboe-europe-aggregated-depth-feed.md).
