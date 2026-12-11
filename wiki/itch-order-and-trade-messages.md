---
type: message
tags: [nasdaq, itch, orders, trades, auction]
sources: [raw/NQTVITCHSpecification.pdf]
spec_version: "TotalView-ITCH 5.0"
updated: 2026-12-10
---

# ITCH 5.0: order, trade and auction messages

All messages start with the common header: `Message Type` @0 (1), `Stock Locate` @1 (2), `Tracking Number` @3 (2), `Timestamp` @5 (6, ns since midnight). Offsets below are byte offsets; "Price(4)" = 4-byte integer, 4 implied decimals. Source: `raw/NQTVITCHSpecification.pdf` sections 1.3–1.8 (doc pp.12–20). See [nasdaq-totalview-itch](nasdaq-totalview-itch.md) for data types.

## Add Order, no MPID: `A` (§1.3.1, p.13), 36 bytes
Order accepted onto the displayable book.
| Field | Off | Len | Type | Notes |
|---|---|---|---|---|
| Order Reference Number | 11 | 8 | Integer | day-unique key |
| Buy/Sell Indicator | 19 | 1 | Alpha | `B` / `S` |
| Shares | 20 | 4 | Integer | |
| Stock | 24 | 8 | Alpha | right-padded |
| Price | 32 | 4 | Price(4) | display price |

## Add Order with MPID: `F` (§1.3.2, p.13), 40 bytes
Same as `A` plus `Attribution` @36 (4, Alpha): market participant identifier. Nasdaq recommends `NSDQ` for firms wanting to show an MPID on unattributed orders.

## Order Executed: `E` (§1.4.1, p.14), 31 bytes
`Order Reference Number` @11 (8), `Executed Shares` @19 (4), `Match Number` @23 (8, day-unique; referenced by Broken Trade). Executions accumulate; subtract from the Add's shares; zero remaining = order dead. Executed at the displayed price.

## Order Executed With Price: `C` (§1.4.2, p.14–15), 36 bytes
As `E` plus `Printable` @31 (1, `Y`/`N`) and `Execution Price` @32 (4, Price(4)). `N` = non-printable: shares will be included in a later bulk print (e.g. cross executions); ignore for time-and-sales/volume to avoid double counting.

## Order Cancel: `X` (§1.4.3, p.15), 23 bytes
Partial cancellation. `Order Reference Number` @11 (8), `Cancelled Shares` @19 (4): shares removed from the display size.

## Order Delete: `D` (§1.4.4, p.15), 19 bytes
`Order Reference Number` @11 (8). All remaining shares removed.

## Order Replace: `U` (§1.4.5, pp.15–16), 35 bytes
`Original Order Reference Number` @11 (8), `New Order Reference Number` @19 (8), `Shares` @27 (4, new *total displayed* quantity), `Price` @31 (4). Side, stock, MPID are not repeated; retain them from the original Add. The new reference number is used for all later updates.

## Trade (non-cross): `P` (§1.5.1, pp.16–17), 44 bytes
Match involving **non-displayable** order types (no Add was ever sent).
`Order Reference Number` @11 (8): **always 0** since 2010-12-06 (null-filled bytes); `Buy/Sell Indicator` @19 (1): **always `B`** since 2014-07-14 regardless of resting side; `Shares` @20 (4); `Stock` @24 (8); `Price` @32 (4); `Match Number` @36 (8). Include in time-and-sales and volume; does not affect the displayed book.

## Cross Trade: `Q` (§1.5.2, p.17), 40 bytes
Sent for all active issues after Opening, Closing and EMC crosses. `Shares` @11 (**8** bytes), `Stock` @19 (8), `Cross Price` @27 (4), `Match Number` @31 (8), `Cross Type` @39 (1): `O` opening cross, `C` closing cross, `H` cross for IPO and halted/paused securities. Shares may be 0 if there was insufficient interest. Do not double count with non-printable executions.

## Broken Trade: `B` (§1.5.3, p.18), 19 bytes
`Match Number` @11 (8) of a previous `E`, `C` or `P`. Final (cannot be reinstated). Irrelevant for pure book building.

## NOII: `I` (§1.6, pp.18–19), 50 bytes
| Field | Off | Len | Type | Notes |
|---|---|---|---|---|
| Paired Shares | 11 | 8 | Integer | matchable at Current Reference Price |
| Imbalance Shares | 19 | 8 | Integer | unpaired shares |
| Imbalance Direction | 27 | 1 | Alpha | `B` buy, `S` sell, `N` none, `O` insufficient orders, `P` paused |
| Stock | 28 | 8 | Alpha | |
| Far Price | 36 | 4 | Price(4) | hypothetical clearing price, cross orders only |
| Near Price | 40 | 4 | Price(4) | cross + continuous orders |
| Current Reference Price | 44 | 4 | Price(4) | |
| Cross Type | 48 | 1 | Alpha | `O`, `C`, `H`, `A` (Extended Trading Close) |
| Price Variation Indicator | 49 | 1 | Alpha | `L` <1%, `1`–`9` = 1..9.99%, `A` 10–19.99%, `B` 20–29.99%, `C` ≥30%, space = n/a |

Dissemination schedule (§1.6): opening cross from 09:25 (every 10 s until 09:28, then every 1 s until 09:30); closing cross from 15:50 (every 10 s until 15:55, then every 1 s until 16:00); halts/IPO/pauses every 1 s starting 1 s after quoting period/trading action release; Extended Trading Close every 5 s from 16:00 to 16:05. Times are as written in the spec (Eastern Time implied; not stated explicitly).

## RPII: `N` (§1.7, pp.19–20), 20 bytes
`Stock` @11 (8), `Interest Flag` @19 (1): `B` buy-side RPI available, `S` sell-side, `A` both, `N` none. Nasdaq-listed securities. The note in the revision log says the RPI *program* ceased 2014-12-31 although the message remains documented.

## Direct Listing with Capital Raise: `O` (§1.8, pp.20–21), 48 bytes
Only for DLCR securities, once per second after the volatility test passes. `Stock` @11 (8), `Open Eligibility Status` @19 (1, `Y`/`N`), `Minimum Allowable Price` @20 (4; 20% below registration statement lower price), `Maximum Allowable Price` @24 (4; 80% above highest price), `Near Execution Price` @28 (4), `Near Execution Time` @32 (8, Integer), `Lower Price Range Collar` @40 (4; 10% below near price), `Upper Price Range Collar` @44 (4; 10% above).

## Source quirks
- The Cross Trade table in the PDF is titled "Trade Message (Non-Cross)" and the MWCB Status table is titled "MWCB Decline Level Message" (copy/paste errors in the source); I used the message types and field lists.
- Cross Trade carries `Shares` as 8 bytes while Trade (`P`) carries 4.

Related: [itch-message-catalog](itch-message-catalog.md), [itch-reference-codes](itch-reference-codes.md), [order-book-reconstruction](order-book-reconstruction.md).
