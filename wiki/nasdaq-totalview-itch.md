---
type: protocol
tags: [nasdaq, us-equities, itch, order-level, binary, multicast]
sources: [raw/NQTVITCHSpecification.pdf]
spec_version: "TotalView-ITCH 5.0 (latest revision-log entry 2023-04-28)"
updated: 2026-12-10
---

# Nasdaq TotalView-ITCH 5.0

Outbound-only, order-level (full depth) market data feed for equities traded on the Nasdaq execution system (Nasdaq, BX, PSX per the Operational Halt message). Carries order-level data for Nasdaq-listed securities and for NYSE, NYSE American, NYSE Arca and BATS-listed securities (`raw/NQTVITCHSpecification.pdf` Overview, doc p.3).

Spec: "Nasdaq TotalView-ITCH 5.0", 36-page PDF (doc footer numbering runs "PAGE 2…PAGE 34"; the table of contents lists section numbers 1.x, but the revision log refers to the same sections as 4.x, an inconsistency in the source).

## What the feed carries
- Order lifecycle: [itch-order-and-trade-messages](itch-order-and-trade-messages.md) (Add, Execute, Cancel, Delete, Replace, Trade, Cross, Broken Trade).
- Administrative / stock-level messages: [itch-system-and-stock-messages](itch-system-and-stock-messages.md) (system events, stock directory, trading action, Reg SHO, market participant position, MWCB, IPO quoting, LULD collar, operational halt).
- Auction data: NOII (Net Order Imbalance Indicator), RPII (retail interest), Direct Listing with Capital Raise price discovery.
- Code tables and appendices: [itch-reference-codes](itch-reference-codes.md).
- Full per-message index: [itch-message-catalog](itch-message-catalog.md).

## Architecture (doc p.3)
- Series of **sequenced, variable-length messages**; length depends on message type. Sequencing/delivery is delegated to a higher-level transport.
- Three transport options: **SoupBinTCP**, **compressed via SoupBinTCP**, **MoldUDP64**. The transport protocols are *not* specified in this document.
- **FPGA version**: broadcast from Carteret, NJ over **MoldUDP64 only**; requires a 10 Gb or 40 Gb connection; payload identical to software version and messages in the same order; GLIMPSE service provides current-book retransmission; the software feed can be used for fault tolerance/DR (p.4).
- **Stock Locate**: a 2-byte integer assigned per instrument per day, starting at 1, announced in [itch-system-and-stock-messages](itch-system-and-stock-messages.md) Stock Directory; stable intraday but *not* stable across days. Meant as an array index. Present at the same offset (1) in all messages; `0` for messages that are not stock-dependent.

## Data types (doc p.4)
- Integers: **big-endian** (network byte order), unsigned unless noted.
- Alpha: ASCII, left-justified, right-padded with spaces.
- `Price (4)`: integer with 4 implied decimals; maximum 200,000.0000 (hex `77359400`, per the spec). `Price (8)`: 8 implied decimals (used only in MWCB Decline Level).
- Timestamps: 6-byte integer, **nanoseconds since midnight**. (Midnight timezone is not stated in the spec.)
- Common header of every message: Message Type (offset 0, 1 byte), Stock Locate (1, 2), Tracking Number (3, 2, "Nasdaq internal"), Timestamp (5, 6). Body starts at offset 11.

## Order book handling rules (from the spec text)
- Add Order creates an order keyed by Order Reference Number (day-unique 8-byte integer).
- Modifications are cumulative and always reference that number: Executed, Executed With Price, Cancel reduce shares; Delete removes; Replace removes the old reference and creates a new one (side, stock and MPID are *not* repeated; keep them from the original Add).
- Non-displayed orders never produce an Add; their executions arrive as Trade (non-cross) messages. Cross executions are reported as one bulk Cross Trade message per symbol.
- Executions flagged non-printable (Executed With Price with `Printable = N`) should be ignored for time-and-sales/volume to avoid double counting (bulk cross print covers them).
- A Broken Trade refers to a Match Number; trade breaks are final.

## Session flow (System Event codes)
`O` start of messages → `S` start of system hours → `Q` start of market hours → `M` end of market hours → `E` end of system hours → `C` end of messages. Broken Trade and Order Delete may still arrive after `E`. See [itch-reference-codes](itch-reference-codes.md).

## Version history highlights (Appendix A, p.22–29)
- 2023-04-28: Direct Listing with Capital Raise message (`O`); new NOII Imbalance Direction `P` (Paused).
- 2022-07-14: ETP Leverage Factor description updated for non-integer leverage.
- 2022-01-07: NOII Cross Type `A` (Extended Trading Close).
- 2018-05-03: version number reverted to 5.0 (to avoid confusion with product code version) after a "5.x" numbering for the 2018-03-03 release that added Operational Halt (`h`).
- 2017-09: LULD Auction Collar (`J`); Market Category `V` (IEX).
- 2013-07/08: version 5.0 introduces Stock Locate, tracking number, MWCB, IPO quoting `K`, enhanced Stock Directory, new timestamp format and offsets.
- 2008-10: ITCH 4.0: binary integers, nanosecond timestamps, Order Replace.
- Removed in later versions: separate seconds/milliseconds timestamp messages (ITCH 3.0 era; now every message has a 6-byte timestamp), RPII "G" renamed "N" (2013-01-08), Trading State `R` and `V` removed.

Comparison with Eurex's feed: [itch-vs-eobi-comparison](itch-vs-eobi-comparison.md).
Spec support contact: clientsuccess@nasdaq.com (doc p.21).
