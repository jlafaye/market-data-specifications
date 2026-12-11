---
type: message
tags: [nasdaq, itch, catalog]
sources: [raw/NQTVITCHSpecification.pdf]
spec_version: "TotalView-ITCH 5.0"
updated: 2026-12-10
---

# ITCH 5.0 message catalog

Message type is the first byte (ASCII). **Length** is *derived* by me from the last field's offset + length (the spec does not state total lengths). Source: `raw/NQTVITCHSpecification.pdf` section noted.

| Type | Message | Length (derived) | Section | Page |
|---|---|---|---|---|
| `S` | System Event | 12 | 1.1 | [itch-system-and-stock-messages](itch-system-and-stock-messages.md) |
| `R` | Stock Directory | 39 | 1.2.1 | same |
| `H` | Stock Trading Action | 25 | 1.2.2 | same |
| `Y` | Reg SHO Short Sale Price Test Restricted Indicator | 20 | 1.2.3 | same |
| `L` | Market Participant Position | 26 | 1.2.4 | same |
| `V` | MWCB Decline Level | 35 | 1.2.5.1 | same |
| `W` | MWCB Status | 12 | 1.2.5.2 | same |
| `K` | IPO Quoting Period Update | 28 | 1.2.6 | same |
| `J` | LULD Auction Collar | 35 | 1.2.7 | same |
| `h` | Operational Halt | 21 | 1.2.8 | same |
| `A` | Add Order (no MPID) | 36 | 1.3.1 | [itch-order-and-trade-messages](itch-order-and-trade-messages.md) |
| `F` | Add Order with MPID attribution | 40 | 1.3.2 | same |
| `E` | Order Executed | 31 | 1.4.1 | same |
| `C` | Order Executed With Price | 36 | 1.4.2 | same |
| `X` | Order Cancel (partial) | 23 | 1.4.3 | same |
| `D` | Order Delete | 19 | 1.4.4 | same |
| `U` | Order Replace | 35 | 1.4.5 | same |
| `P` | Trade (non-cross) | 44 | 1.5.1 | same |
| `Q` | Cross Trade | 40 | 1.5.2 | same |
| `B` | Broken Trade | 19 | 1.5.3 | same |
| `I` | NOII (Net Order Imbalance Indicator) | 50 | 1.6 | same |
| `N` | Retail Price Improvement Indicator (RPII) | 20 | 1.7 | same |
| `O` | Direct Listing with Capital Raise price discovery | 48 | 1.8 | same |

All 23 types share the 11-byte header described in [nasdaq-totalview-itch](nasdaq-totalview-itch.md). Types used to maintain a displayed book: `A F E C X D U` (and `R` for instrument mapping). Messages that do not affect the book: `P Q B I N O` and the administrative ones.

Not in this spec: transport framing (SoupBinTCP / MoldUDP64), Glimpse snapshot protocol, seconds/timestamp-only messages (removed since 4.0/5.0).

Related: [itch-reference-codes](itch-reference-codes.md), [itch-vs-eobi-comparison](itch-vs-eobi-comparison.md).
