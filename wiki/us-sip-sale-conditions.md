---
type: comparison
tags: [sip, sale-condition, utdf, cts, us-equities, trade-conditions]
sources: [raw/UTP_Data_Feed_Services_Specification_v4.1.pdf, raw/CTS_Pillar_Output_Specification_v2.11b.pdf]
spec_version: "UTP 4.1 (Sept 2026) §3.14; CTS 2.11b (2026-01-29) Sale Condition field description pp.82-84"
updated: 2026-12-11
---

# US SIP sale condition codes: UTP (UTDF) vs CTA (CTS)

Sources: UTP spec §3.14.1-3.14.5 (pp.47-52) and CTS Sale Condition field description (pp.82-84). Pages: [utp-sip-data-feed](utp-sip-data-feed.md), [cta-sip-cts-cqs-pillar](cta-sip-cts-cqs-pillar.md), analysis [us-equities-block-trades-and-rpi](us-equities-block-trades-and-rpi.md).

**The same letter can mean different things in the two feeds.** Main differences: `B` (UTP bunched trade, CTS average price trade), `E` (UTP unused placeholder, CTS automatic execution), `T` (UTP Form T, CTS extended hours trade), regular sale (UTP `@`, CTS space), `K` (UTP Rule 155 only, CTS Rule 127 or 155), `8` (UTP placeholder for 611 exempt, CTS reserved) and `9` (different update rules). Codes defined only in UTP: `@`, `A`, `D`, `G`, `S`, `W`, `Y`, `1`.

## How to read the update columns
- **UTP** (`UTP updates`), five flags in order: consolidated high/low, consolidated last, market-center high/low, market-center last, volume. `Y` yes, `N` no, `T` TBD in the spec, `1` and `2` refer to UTP notes below.
- **CTS** (`CTS updates`), six flags in order: consolidated last, consolidated high/low, consolidated open, participant last, participant high/low, volume. `#2`, `#3`, `#4` refer to CTS notes below.
- **UTP byte** is the position in the four-character sale condition field: 1 settlement type (`@`, `C`, `N`, `R`, `Y`), 2 reason for trade-through exemption (`F`, `O`, `4`-`9`), 3 extended hours or sequence (`T`, `L`, `Z`, `U`), 4 SRO trade detail (everything else). CTS uses the same four categories, but per-code positions were not copied from the CTS spec. Unused positions are spaces.

| Code | UTP condition | UTP byte | UTP updates | CTS condition | CTS updates |
|---|---|---|---|---|---|
| `@` | Regular Sale | 1 | `Y Y Y Y Y` | not defined |  |
| `(space)` | not defined |  |  | Regular Sale | `Y Y #4 Y Y Y` |
| `A` | Acquisition | 4 | `Y Y Y Y Y` | not defined |  |
| `B` | Bunched Trade | 4 | `Y Y Y Y Y` | Average Price Trade | `N N N N N Y` |
| `C` | Cash Sale | 1 | `N N N N Y` | Cash Trade (same day clearing) | `N N N N N Y` |
| `D` | Distribution | 4 | `Y Y Y Y Y` | not defined |  |
| `E` | Placeholder | 4 | `T T T T T` | Automatic Execution | `Y Y #4 Y Y Y` |
| `F` | Intermarket Sweep | 2 | `Y Y Y Y Y` | Inter-market Sweep Order | `Y Y #4 Y Y Y` |
| `G` | Bunched Sold Trade | 4 | `Y 1 Y 1 Y` | not defined |  |
| `H` | Price Variation Trade | 4 | `N N N N Y` | Price Variation Trade | `N N N N N Y` |
| `I` | Odd Lot Trade | 4 | `N N N N Y` | Odd Lot Trade | `N N N N N Y` |
| `K` | Rule 155 Trade (AMEX) | 4 | `Y Y Y Y Y` | Rule 127 (NYSE only) or Rule 155 (NYSE American only) | `Y Y #4 Y Y Y` |
| `L` | Sold Last | 3 | `Y 2 Y Y Y` | Sold Last (late reporting) | `#3 Y #4 Y Y Y` |
| `M` | Market Center Official Close | 4 | `N N Y Y N` | Market Center Official Close | `N N N Y Y N` |
| `N` | Reserved | 1 | `N N N N T` | Reserved | `N N N N N T` |
| `O` | Opening Prints | 2 | `Y Y Y Y Y` | Market Center Opening Trade | `Y Y Y Y Y Y` |
| `P` | Prior Reference Price | 4 | `Y 1 Y 1 Y` | Prior Reference Price | `#2 Y #4 #2 Y Y` |
| `Q` | Market Center Official Open | 4 | `N N Y N N` | Market Center Official Open | `N N Y N Y N` |
| `R` | Seller | 1 | `N N N N Y` | Seller | `N N N N N Y` |
| `S` | Split Trade | 4 | `Y Y Y Y Y` | not defined |  |
| `T` | Form T | 3 | `N N N N Y` | Extended Hours Trade | `N N N N N Y` |
| `U` | Extended hours (sold out of sequence) | 3 | `N N N N Y` | Extended Hours Sold (out of sequence) | `N N N N N Y` |
| `V` | Contingent Trade | 4 | `N N N N Y` | Contingent Trade | `N N N N N Y` |
| `W` | Average Price Trade | 4 | `N N N N Y` | not defined |  |
| `X` | Cross/Periodic Auction Trade | 4 | `Y Y Y Y Y` | Cross/Periodic Auction Trade | `Y Y #4 Y Y Y` |
| `Y` | Yellow Flag Regular Trade | 1 | `Y Y Y Y Y` | not defined |  |
| `Z` | Sold (out of sequence) | 3 | `Y 1 Y 1 Y` | Sold (out of sequence) | `#2 Y #4 #2 Y Y` |
| `1` | Stopped Stock (regular trade) | 4 | `Y Y Y Y Y` | not defined |  |
| `4` | Derivatively priced | 2 | `Y 1 Y 1 Y` | Derivatively Priced | `#2 Y #4 #2 Y Y` |
| `5` | Re-Opening Prints | 2 | `Y Y Y Y Y` | Market Center Reopening Trade | `Y Y #4 Y Y Y` |
| `6` | Closing Prints | 2 | `Y Y Y Y Y` | Market Center Closing Trade | `Y Y #4 Y Y Y` |
| `7` | Qualified Contingent Trade | 2 | `N N N N Y` | Qualified Contingent Trade | `N N N N N Y` |
| `8` | Placeholder for 611 exempt | 2 | `T T T T T` | Reserved | `N N N N N T` |
| `9` | Corrected Consolidated Close (listing market) | 2 | `Y Y N N N` | Corrected Consolidated Close per listing market | `Y Y N N N N` |

## Notes
- **UTP note 1:** update only if the trade is the first or only last-sale-eligible trade of the business day from any UTP participant. **UTP note 2:** update the consolidated last only if received before the End of Last Sale Eligibility control message (16:00:10 ET); afterwards only the market-center last is updated.
- **CTS notes:** `#2` yes only if it is the only qualifying last; `#3` yes if it is the only qualifying last, or from the same participant as the last, or from the listing market; `#4` yes if it is the first or only qualifying trade of the day.
- **Multiple conditions on one trade:** any single "No" takes precedence and the trade does not update that statistic (UTP §3.14.2 notes; CTS multiple sale condition rule). In CTS, if all qualify including a code with a note, the note criteria apply.
- **`M` and `Q`** update only the market center's own close/open values, not the consolidated market (UTP notes 3-4); they may not be supported by all participants.
- **`W`** (UTP) is used by some participants for stopped stock; it affects volume only (UTP note 5). **`Y`** conveys a market center's technical difficulties (UTP note 7). **`9`** is only allowed from the listing market, volume always zero, rejected if received earlier than 30 seconds after the close (UTP note 8).
- **`I` odd lot:** UTP rejects current-day reports below a round lot unless the condition is `I` (UTP note 6). **`T`** Form T applies to trades executed 00:00-09:30 and 16:00:01-20:00; **`U`** applies to the same windows when reported more than 10 seconds late (UTP §3.14.5 notes 1-2).
- **Trade Through Exempt flag:** UTP also requires the Rule 611 flag `X` (exempt) or space and restricts the allowed byte combinations (UTP §3.14.4); not repeated here.
- No code is an explicit block-trade flag; see [us-equities-block-trades-and-rpi](us-equities-block-trades-and-rpi.md).
