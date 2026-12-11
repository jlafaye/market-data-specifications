# Log

Append-only. Format: `## [YYYY-MM-DD] <ingest|query|lint> | <title>`

## [2026-12-10] init | Wiki bootstrapped
- Created CLAUDE.md schema, wiki/index.md, wiki/log.md, raw/ and wiki/sources/ directories.

## [2026-12-10] ingest | Nasdaq TotalView-ITCH 5.0 and Eurex T7 EOBI 8.0.4
- Sources: raw/NQTVITCHSpecification.pdf (36 pp, read in full), raw/T7_EOBI_Manual_v.8.0.4.pdf (97 pp, read in full via text; figures not viewed).
- Created protocol pages: nasdaq-totalview-itch, eurex-t7-eobi.
- Created message/enum pages: itch-message-catalog, itch-order-and-trade-messages, itch-system-and-stock-messages, itch-reference-codes, eobi-message-catalog, eobi-datagram-and-data-types, eobi-order-book-messages, eobi-trade-and-request-messages, eobi-state-and-reference-messages, eobi-snapshot-and-recovery, eobi-enums.
- Created concept/comparison pages: order-book-reconstruction, t7-timestamps, itch-vs-eobi-comparison.
- Created source summaries: sources/nasdaq-totalview-itch-5-0-spec, sources/t7-eobi-manual-8-0-4.
- Updated: index.md.
- Open: message lengths are derived from offsets, not stated in sources; EOBI is release 8.0 (2020), newer releases not covered; ITCH transport (SoupBinTCP, MoldUDP64, Glimpse) not specified in the source.

## [2026-12-10] ingest | CME MDP 3.0 Market Data (Confluence overview page)
- Source: raw/cme-mdp-3-0-market-data.html (saved via curl; content read via fetch tool, truncated after the Pub/Sub SBE recovery row; sections 2-4 unread).
- Created: cme-mdp-3-0, sources/cme-mdp-3-0-market-data-page. Updated: index.md.
- Open: no timestamp info on this page; child pages (Message Specification, SBE, Messaging Concepts, Book Management, Recovery, Channel Guide) not yet fetched.

## [2026-12-10] ingest | OPRA Pillar spec v6.4c and CME MDP 3.0 child pages
- Sources: raw/OPRA_Pillar_Output_Specification.pdf (85 pp; skipped section 8, App. B, most of App. D); raw/cme-mdp-3-0-*.html (SBE, Message Specification index, SBE Technical Headers, SBE Message Header, Admin Heartbeat, Trade Summary, Book Management, MBOFD Book Management, Recovery, MBP/MBOFD Market Recovery), content read via fetch tool.
- Created: opra-pillar, opra-messages, timestamp-resolution-comparison, sources/opra-pillar-output-spec-6-4c, sources/cme-mdp-3-0-child-pages. Updated: cme-mdp-3-0, index.md.
- Open: CME Core schema / template IDs / field tables / MDEntryTime not read; OPRA clock accuracy not stated; CME SendingTime page text mixes ns resolution with us accuracy.

## [2026-12-10] ingest | Cboe Titanium Europe TRF BOE v2.0.40
- Source: raw/BATS_Europe_TRF_BOE2_Specification.pdf (79 pp; skipped bitfield maps, most optional fields, port attributes, quote and session response tables).
- Created: cboe-trf-boe-2, sources/cboe-trf-boe-2-spec. Updated: index.md, timestamp-resolution-comparison.
- Note: order-entry/trade-reporting protocol, not market data; PITCH (where reported trades are published) is not in the sources.

## [2026-12-11] lint | Wikilinks converted to GitHub-compatible relative links
- Replaced all `[[page]]` links (152) with `[page](page.md)` / `[page](../page.md)` across wiki/; no broken targets found.
- Updated CLAUDE.md page convention accordingly.

## [2026-12-11] ingest | Cboe US PITCH, Cboe Europe Aggregated Depth Feed (BOTC), SSE MDGW, SZSE Binary/STEP
- Sources: raw/Cboe_US_Equities_Options_Multicast_PITCH_Specification.pdf (v2.41.87, 118 pp; skipped GRP/spin field tables, address tables, options detail), raw/Cboe_Europe_RTS_Realtime_Feed_Specification.pdf (v1.0.7, read in full), raw/SSE_IS120_BINARY_Interface_Spec_v0.63.pdf and raw/SSE_IS120_STEP_Interface_Spec_v0.63.pdf (Chinese; STEP skimmed), raw/SZSE_Binary_Market_Data_Interface_Spec_v1.15.pdf and raw/SZSE_STEP_Market_Data_Interface_Spec_v1.16.pdf (Chinese; STEP skimmed).
- Created: cboe-us-multicast-pitch, cboe-europe-aggregated-depth-feed, sse-mdgw-binary-step, szse-mdgw-binary-step and four sources/ summaries. Updated: index.md, timestamp-resolution-comparison.
- Mapping used: BATS = BZX, BATSY = BYX, DirectEdge X/Y = EDGX/EDGA; "Europe tape (BOTC)" = Cboe Aggregated Depth Feed (BOTC = Cboe UK APA segment). Cboe Europe Multicast PITCH 6.70 was downloaded but not ingested (not requested).
- Open: SSE stock tick-by-tick delivery not in the Binary volume; SZSE/SSE time zones; BXE lit MIC inconsistency in the Europe spec; PITCH BYX/EDGA date anchor; later SZSE spec versions to be confirmed.

## [2026-12-11] ingest | US SIP specs: UTP v4.1, CTS and CQS Pillar v2.11b
- Sources: raw/UTP_Data_Feed_Services_Specification_v4.1.pdf, raw/CTS_Pillar_Output_Specification_v2.11b.pdf, raw/CQS_Pillar_Output_Specification_v2.11b.pdf (partial reads; admin/control/summary messages, appendages and appendices skipped).
- Created: utp-sip-data-feed, cta-sip-cts-cqs-pillar, us-equities-block-trades-and-rpi (analysis, answers the 2026-12-11 query), sources/sip-specs. Updated: index.md, timestamp-resolution-comparison.
- Finding: no explicit block-trade flag in UTDF/CTS; closest code is `K` (CTS Rule 127/155; UTP Rule 155). Retail interest indicators (A/B/C) exist on UQDF and CQS quotes.
- Open: CQS/UTP quote layouts and appendages, CTA ETH variants, MoldUDP64, UTP 4.1 vs earlier versions.

## [2026-12-11] query | US SIP sale condition code table
- Created: us-sip-sale-conditions (comparison table, UTP vs CTS, from utp-sip-data-feed and cta-sip-cts-cqs-pillar sources). Updated: utp-sip-data-feed, cta-sip-cts-cqs-pillar, us-equities-block-trades-and-rpi, index.md.

## [2026-12-11] query | SIP trade field code values
- Added trade field code value tables to utp-sip-data-feed (price change, trade-through exempt, cancel type, as-of action) and cta-sip-cts-cqs-pillar (instrument type, indicators, cancel/error action, stop stock, short sale restriction, held trade, TRF id). Flagged unclear held-trade asterisk footnote.
