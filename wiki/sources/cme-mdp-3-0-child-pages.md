---
type: source-summary
tags: [cme, mdp3, sbe]
sources: [raw/cme-mdp-3-0-sbe.html, raw/cme-mdp-3-0-message-specification.html, raw/cme-mdp-3-0-sbe-technical-headers.html, raw/cme-mdp-3-0-sbe-message-header.html, raw/cme-mdp-3-0-admin-heartbeat.html, raw/cme-mdp-3-0-trade-summary.html, raw/cme-mdp-3-0-book-management.html, raw/cme-mdp-3-0-mbofd-book-management.html, raw/cme-mdp-3-0-recovery.html, raw/cme-mdp-3-0-mbp-mbofd-market-recovery.html]
spec_version: "not stated; pages dated Dec 2024 - Oct 2025"
updated: 2026-12-10
---

# CME MDP 3.0 child pages (Confluence, space EPICSANDBOX)

Base URL `https://cmegroupclientsite.atlassian.net/wiki/spaces/EPICSANDBOX/pages/<id>`; anonymous access. Raw HTML copies are the Confluence page shells saved with curl; content was read through a fetch tool, so the wiki reflects those extracts. All are children of [cme-mdp-3-0-market-data-page](cme-mdp-3-0-market-data-page.md).

| Page | id | Updated | Content used |
|---|---|---|---|
| Simple Binary Encoding | 457418645 | Jan 17 2025 | SBE overview, little-endian, timestamp example |
| Message Specification | 457323107 | Dec 26 2024 | index only (feed types, template links) |
| SBE Technical Headers | 457638617 | Dec 26 2024 | UDP/TCP headers: `MsgSeqNum`, `SendingTime` |
| SBE Message Header | 457325932 | n/a | `MsgSize`, `BlockLength`, `TemplateID`, `SchemaID`, `Version` (uInt16 each) |
| Admin Heartbeat | 457605848 | Feb 19 (year not shown) | heartbeat, 30 s |
| Trade Summary | 457418925 | May 12 (year not shown) | trade summary message, `TransactTime`, `MatchEventIndicator` |
| Book Management / MBOFD Book Management | 457223312 / 457605721 | Jan 10 2025 / Dec 23 2024 | MBOFD update actions and priority rules |
| Recovery / MBP and MBOFD Market Recovery | 457419188 / 457672425 | Jan 10 2025 / Oct 1 2025 | recovery procedure |

**Not read (gaps):** Message Schema (457225459), Core Schema children (Incremental Refresh 457226984 is an index; leaves Trade Summary 457227733, MBP and MBOFD 457227795, MBOFD 457575222, Volume 457423039, Tag Usage 457640387, Snapshot 457574196, Security Definition 457672532, Security Status 457227045), MBP/Implied book pages, Natural Refresh 457705188, TCP/Instrument Recovery, Channel Reset, Dissemination, Statistics, Security Status, Channel Guide, Messaging Concepts (457418837; body empty in fetch), SBE Decoding Example. Those hold template IDs, field tables, `MDEntryTime`-type fields and byte offsets.

**Contradiction flagged:** SBE page says `SendingTime` is nanoseconds since the Unix epoch yet "synced to a master clock to microsecond accuracy" (resolution vs accuracy; not a true contradiction but easy to misread).

Pages: [cme-mdp-3-0](../cme-mdp-3-0.md), [timestamp-resolution-comparison](../timestamp-resolution-comparison.md).
