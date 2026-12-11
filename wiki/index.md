# Index

Catalog of all wiki pages. Updated on every ingest.

## Protocols & Venues
- [nasdaq-totalview-itch](nasdaq-totalview-itch.md): Nasdaq TotalView-ITCH 5.0, order-level US equities feed (architecture, data types, rules, version history).
- [eurex-t7-eobi](eurex-t7-eobi.md): Eurex/Xetra T7 Enhanced Order Book Interface 8.0, order-level derivatives + cash feed.
- [opra-pillar](opra-pillar.md): OPRA consolidated US options feed v6.4c: block framing, sequencing, retransmission, failure recovery, schedule.
- [cboe-trf-boe-2](cboe-trf-boe-2.md): Cboe Europe TRF Binary Order Entry v2.0.40 (post-trade reporting over TCP; session, headers, trade capture messages, DateTime). Not a market data feed.
- [utp-sip-data-feed](utp-sip-data-feed.md): UTP SIP (UTDF trades, UQDF quotes) v4.1 for Nasdaq-listed securities; header, trade messages, sale conditions, retail interest code.
- [cta-sip-cts-cqs-pillar](cta-sip-cts-cqs-pillar.md): CTA SIP CTS (trades) and CQS (quotes) Pillar multicast output v2.11b for Tape A/B; block header, Timestamp 1, sale conditions, retail interest indicator.
- [cboe-us-multicast-pitch](cboe-us-multicast-pitch.md): Cboe US Multicast PITCH 2.41.87: BZX (BATS), BYX, EDGX, EDGA equities + options; framing, time model, order/trade/auction messages.
- [cboe-europe-aggregated-depth-feed](cboe-europe-aggregated-depth-feed.md): Cboe Europe Aggregated Depth Feed 1.0.7 (RTS 1/2 tape over Kafka; BXE/CXE/DXE, APA incl. BOTC and CAPA).
- [sse-mdgw-binary-step](sse-mdgw-binary-step.md): Shanghai Stock Exchange market data gateway (IS120) BINARY and STEP 0.63 (Chinese-language spec).
- [szse-mdgw-binary-step](szse-mdgw-binary-step.md): Shenzhen Stock Exchange market data Binary 1.15 and STEP/FAST 1.16 (Chinese-language spec).
- [cme-mdp-3-0](cme-mdp-3-0.md): CME MDP 3.0 services/features overview (SBE, packet/message headers, timestamps, MBOFD, trade summary, recovery); Core schema field tables not yet ingested.

## Messages, Fields & Enums
### ITCH 5.0
- [itch-message-catalog](itch-message-catalog.md): all 23 message types with derived lengths.
- [itch-order-and-trade-messages](itch-order-and-trade-messages.md): Add, Execute, Cancel, Delete, Replace, Trade, Cross, Broken Trade, NOII, RPII, DLCR field tables.
- [itch-system-and-stock-messages](itch-system-and-stock-messages.md): System Event, Stock Directory, Trading Action, Reg SHO, MPP, MWCB, IPO, LULD, Operational Halt.
- [itch-reference-codes](itch-reference-codes.md): reason codes, market category, issue classification/sub-type and other enums.
### OPRA 6.4c
- [opra-messages](opra-messages.md): message header, layouts (last sale, quotes, BBO appendages, admin, control, series mapping), enums.
### EOBI 8.0
- [eobi-message-catalog](eobi-message-catalog.md): template IDs, FIX types, derived sizes for every message.
- [eobi-datagram-and-data-types](eobi-datagram-and-data-types.md): packet header, message header, encodings, duplicate detection, IP TOS.
- [eobi-order-book-messages](eobi-order-book-messages.md): Order Add/Modify/Delete/Executions, Auction BBO/Clearing Price, Top of Book.
- [eobi-trade-and-request-messages](eobi-trade-and-request-messages.md): Execution Summary, Trade Report/Reversal, Quote/Cross Request, Heartbeat.
- [eobi-state-and-reference-messages](eobi-state-and-reference-messages.md): Product/Instrument/Mass state changes, Add Complex Instrument.
- [eobi-snapshot-and-recovery](eobi-snapshot-and-recovery.md): snapshot cycle, recovery procedures, availability by product state, reference data.
- [eobi-enums](eobi-enums.md): all enumerations.

## Concepts
- [order-book-reconstruction](order-book-reconstruction.md): book-maintenance rules per feed.
- [t7-timestamps](t7-timestamps.md): T7 timestamp points and EOBI↔ETI field mapping.

## Comparisons
- [timestamp-resolution-comparison](timestamp-resolution-comparison.md): timestamp width, epoch, resolution and event/packet times across ITCH, EOBI, CME MDP 3.0 and OPRA.
- [itch-vs-eobi-comparison](itch-vs-eobi-comparison.md): side-by-side of the two feeds.

- [us-sip-sale-conditions](us-sip-sale-conditions.md): UTP (UTDF) vs CTS sale condition codes with their effect on last/high/low/open/volume.

## Analyses
- [us-equities-block-trades-and-rpi](us-equities-block-trades-and-rpi.md): how block trades and retail price improvement show up (or not) in ITCH, PITCH and the SIPs.

## Sources
- [nasdaq-totalview-itch-5-0-spec](sources/nasdaq-totalview-itch-5-0-spec.md)
- [t7-eobi-manual-8-0-4](sources/t7-eobi-manual-8-0-4.md)
- [cme-mdp-3-0-market-data-page](sources/cme-mdp-3-0-market-data-page.md)
- [cme-mdp-3-0-child-pages](sources/cme-mdp-3-0-child-pages.md)
- [opra-pillar-output-spec-6-4c](sources/opra-pillar-output-spec-6-4c.md)
- [cboe-trf-boe-2-spec](sources/cboe-trf-boe-2-spec.md)
- [cboe-us-multicast-pitch-spec](sources/cboe-us-multicast-pitch-spec.md)
- [cboe-europe-aggregated-depth-feed-spec](sources/cboe-europe-aggregated-depth-feed-spec.md)
- [sse-mdgw-spec](sources/sse-mdgw-spec.md)
- [szse-mdgw-spec](sources/szse-mdgw-spec.md)
- [sip-specs](sources/sip-specs.md)
