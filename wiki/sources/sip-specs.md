---
type: source-summary
tags: [sip, utp, cta, us-equities]
sources: [raw/UTP_Data_Feed_Services_Specification_v4.1.pdf, raw/CTS_Pillar_Output_Specification_v2.11b.pdf, raw/CQS_Pillar_Output_Specification_v2.11b.pdf]
spec_version: "UTP 4.1 (Sept 2026); CTS/CQS 2.11b (2026-01-29)"
updated: 2026-12-11
---

# US SIP specifications: UTP, CTS, CQS

- `raw/UTP_Data_Feed_Services_Specification_v4.1.pdf` (61 pp) from https://www.utpplan.com/DOC/UtpBinaryOutputSpec.pdf, **UTP Data Feed Services Specification v4.1** (UTDF trades + UQDF quotes), Sept 2026, "Revised - Trading Action Code".
- `raw/CTS_Pillar_Output_Specification_v2.11b.pdf` (110 pp) from https://www.ctaplan.com/publicdocs/ctaplan/CTS_Pillar_Output_Specification.pdf, **CTS Multicast Output Binary Specification v2.11b**, January 29, 2026.
- `raw/CQS_Pillar_Output_Specification_v2.11b.pdf` (106 pp) from https://www.ctaplan.com/publicdocs/ctaplan/CQS_Pillar_Output_Specification.pdf, **CQS Multicast Output Binary Specification v2.11b**, January 29, 2026.
- Downloaded 2026-12-11. A search also listed an extended-trading-hours CQS Pillar variant (v2.12, May 2026) and snapshot, input and odd-lot specifications: **not ingested**. Older UTP versions (3.0a, 3.0c) exist.
- Read: UTP §1-3 (data types, header, quote/trade messages, retail interest code, sale conditions) and skim of admin/control; CTS framing, header, trade layouts, sale condition field description; CQS framing and Retail Interest Indicator. **Skipped**: most administrative, control, summary and market status messages, appendages, symbol routing tables and appendices.
- Not in sources: MoldUDP64, the UTP/CTA symbol files, the CTA/UTP Plan documents.
- Pages: [utp-sip-data-feed](../utp-sip-data-feed.md), [cta-sip-cts-cqs-pillar](../cta-sip-cts-cqs-pillar.md), [us-equities-block-trades-and-rpi](../us-equities-block-trades-and-rpi.md).
