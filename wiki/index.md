# Index

Catalog of all wiki pages. Updated on every ingest.

## Protocols & Venues
- [[nasdaq-totalview-itch]]: Nasdaq TotalView-ITCH 5.0, order-level US equities feed (architecture, data types, rules, version history).
- [[eurex-t7-eobi]]: Eurex/Xetra T7 Enhanced Order Book Interface 8.0, order-level derivatives + cash feed.
- [[opra-pillar]]: OPRA consolidated US options feed v6.4c: block framing, sequencing, retransmission, failure recovery, schedule.
- [[cboe-trf-boe-2]]: Cboe Europe TRF Binary Order Entry v2.0.40 (post-trade reporting over TCP; session, headers, trade capture messages, DateTime). Not a market data feed.
- [[cme-mdp-3-0]]: CME MDP 3.0 services/features overview (SBE, packet/message headers, timestamps, MBOFD, trade summary, recovery); Core schema field tables not yet ingested.

## Messages, Fields & Enums
### ITCH 5.0
- [[itch-message-catalog]]: all 23 message types with derived lengths.
- [[itch-order-and-trade-messages]]: Add, Execute, Cancel, Delete, Replace, Trade, Cross, Broken Trade, NOII, RPII, DLCR field tables.
- [[itch-system-and-stock-messages]]: System Event, Stock Directory, Trading Action, Reg SHO, MPP, MWCB, IPO, LULD, Operational Halt.
- [[itch-reference-codes]]: reason codes, market category, issue classification/sub-type and other enums.
### OPRA 6.4c
- [[opra-messages]]: message header, layouts (last sale, quotes, BBO appendages, admin, control, series mapping), enums.
### EOBI 8.0
- [[eobi-message-catalog]]: template IDs, FIX types, derived sizes for every message.
- [[eobi-datagram-and-data-types]]: packet header, message header, encodings, duplicate detection, IP TOS.
- [[eobi-order-book-messages]]: Order Add/Modify/Delete/Executions, Auction BBO/Clearing Price, Top of Book.
- [[eobi-trade-and-request-messages]]: Execution Summary, Trade Report/Reversal, Quote/Cross Request, Heartbeat.
- [[eobi-state-and-reference-messages]]: Product/Instrument/Mass state changes, Add Complex Instrument.
- [[eobi-snapshot-and-recovery]]: snapshot cycle, recovery procedures, availability by product state, reference data.
- [[eobi-enums]]: all enumerations.

## Concepts
- [[order-book-reconstruction]]: book-maintenance rules per feed.
- [[t7-timestamps]]: T7 timestamp points and EOBI↔ETI field mapping.

## Comparisons
- [[timestamp-resolution-comparison]]: timestamp width, epoch, resolution and event/packet times across ITCH, EOBI, CME MDP 3.0 and OPRA.
- [[itch-vs-eobi-comparison]]: side-by-side of the two feeds.

## Analyses
_(none yet)_

## Sources
- [[nasdaq-totalview-itch-5-0-spec]]
- [[t7-eobi-manual-8-0-4]]
- [[cme-mdp-3-0-market-data-page]]
- [[cme-mdp-3-0-child-pages]]
- [[opra-pillar-output-spec-6-4c]]
- [[cboe-trf-boe-2-spec]]
