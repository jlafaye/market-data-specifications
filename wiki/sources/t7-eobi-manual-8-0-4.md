---
type: source-summary
tags: [eurex, eobi, t7]
sources: [raw/T7_EOBI_Manual_v.8.0.4.pdf]
spec_version: "T7 Release 8.0 EOBI Manual v8.0.4, build 80.5.35.ga-80005030-42, 2020-03-02"
updated: 2026-12-10
---

# Source: T7_EOBI_Manual_v.8.0.4.pdf

- Origin: eurex.com resource blob 1891022 (T7 Enhanced Order Book Interface Manual, T7 Release 8.0), downloaded 2026-12-10.
- 97 PDF pages; read **in full via extracted text**. The figures (Pictures 1–8: interface landscape, zig-zag order book, datagram structure, snapshot cycle, timestamp overview) were not viewed; their content is only known from surrounding prose. The XSD schema referenced by each layout ("T7 EOBI Schema (XSD) file") is not included in this source.
- Content: characteristics, order book management, timestamps, availability per product state, datagram structure, data types, all message layouts, appendices (product scope, synthetic prices, EOBI/ETI linking, multicast reference, IP TOS classification), change log from release 7.0.

Caveats:
- It is release 8.0 from March 2020; the manual notes there is no layout-level backward compatibility between releases.
- Appendix A.4 does not list multicast addresses; it refers to the "Exchange and Settlement Network Access" document and T7 RDI.
- Message sizes and TemplateID-to-size mapping are derived in the wiki from offsets, not stated in the manual.

Pages derived: [eurex-t7-eobi](../eurex-t7-eobi.md), [eobi-datagram-and-data-types](../eobi-datagram-and-data-types.md), [eobi-message-catalog](../eobi-message-catalog.md), [eobi-order-book-messages](../eobi-order-book-messages.md), [eobi-trade-and-request-messages](../eobi-trade-and-request-messages.md), [eobi-state-and-reference-messages](../eobi-state-and-reference-messages.md), [eobi-snapshot-and-recovery](../eobi-snapshot-and-recovery.md), [eobi-enums](../eobi-enums.md), [t7-timestamps](../t7-timestamps.md), [itch-vs-eobi-comparison](../itch-vs-eobi-comparison.md), [order-book-reconstruction](../order-book-reconstruction.md).
