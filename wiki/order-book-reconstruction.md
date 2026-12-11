---
type: concept
tags: [order-book, itch, eobi, algorithm]
sources: [raw/NQTVITCHSpecification.pdf, raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "ITCH 5.0; T7 EOBI 8.0.4"
updated: 2026-12-10
---

# Order book reconstruction: rules from the specs

Summary of the book-maintenance rules the two specifications state (not an implementation). Interpretation beyond the quoted rules is marked *(inference)*.

## ITCH 5.0 ([itch-order-and-trade-messages](itch-order-and-trade-messages.md))
1. Map `Stock Locate` → symbol from Stock Directory `R` at start of day. Only `A`/`F` orders are on the displayed book.
2. `A`/`F`: insert by `Order Reference Number` (side, shares, price).
3. `E` / `C` / `X`: subtract shares (cumulative); at 0 remove. `E` executes at the order's price; `C` at its own `Execution Price`. `C` with `Printable = N` must be ignored for volume/time-and-sales.
4. `D`: remove. `U`: remove original reference, insert new reference with the new shares and price, keeping side/stock/MPID *(time priority is lost on replace in Nasdaq's rules, not stated in this spec)*.
5. `P`, `Q`, `B`, `I`, `N`, `O`: no effect on the displayed book. For time-and-sales/volume use `E`, `C`(printable), `P`, `Q`, minus `B` breaks.
6. End of day: `E` (end of system hours) still allows `B` and `D`; `C` is the last message.

## EOBI 8.0 ([eobi-order-book-messages](eobi-order-book-messages.md), [eobi-snapshot-and-recovery](eobi-snapshot-and-recovery.md))
1. Instrument reference from T7 RDI/RDF, plus Add Complex Instrument for intraday-created complex instruments.
2. Initial book from the snapshot channel; apply incrementals with `MsgSeqNum > LastMsgSeqNumProcessed`.
3. Order Add: insert keyed by `(SecurityID, Side, TrdRegTSTimePriority)`.
4. Order Modify: remove key with `TrdRegTSPrevTimePriority`, insert with the new `TrdRegTSTimePriority`, new price/quantity. Order Modify Same Priority: update quantity in place.
5. Order Delete / Order Mass Delete: remove one order / empty the book.
6. Partial Order Execution: reduce `DisplayQty` by `LastQty`; Full Order Execution: remove. Execution Summary is informational; the per-order execution messages must be processed for correctness.
7. Within an atomic unit of work spanning datagrams (`CompletionIndicator = 0`), gather all datagrams before treating the book state as consistent *(inference from §7.1: the unit is atomic at the matching engine)*.
8. Auctions: depth is not published for derivatives; track Auction BBO / Clearing Price; on return to continuous trading the whole visible book is re-published in zig-zag order, with no explicit clear message for previous BBO/clearing prices.
9. Synthetic (implied) prices are not published; derive them from the visible books of related instruments (futures spreads, IPS) if needed.

Both feeds are order-by-order, so price levels are derived by aggregating orders at a price. See [itch-vs-eobi-comparison](itch-vs-eobi-comparison.md).
