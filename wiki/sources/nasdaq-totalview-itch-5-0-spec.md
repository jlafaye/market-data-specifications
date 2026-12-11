---
type: source-summary
tags: [nasdaq, itch]
sources: [raw/NQTVITCHSpecification.pdf]
spec_version: "TotalView-ITCH 5.0, revision log to 2023-04-28"
updated: 2026-12-10
---

# Source: NQTVITCHSpecification.pdf

- Origin: https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/NQTVITCHSpecification.pdf (downloaded 2026-12-10).
- 36 PDF pages; read **in full** (text extracted with pdftotext; layout checked in text form, no figures in this document).
- Content: overview, architecture/transport options, data types, message formats (system, stock, order, trade, NOII, RPII, DLCR), support contact, revision log (Appendix A), symbology, trading action reasons, issue classification and sub-type tables.

Known inconsistencies in the source (recorded in the wiki pages): section numbering 1.x in the body vs 4.x in the revision log; mislabelled table titles (Cross Trade, MWCB Status); text-format wording left in IPO Price description; PDF footers jump (PAGE 22–23 for revision log, appendix E page numbering resets); the revision log mentions EMC system event codes and cross type `E` not present in the current tables.

Pages derived: [nasdaq-totalview-itch](../nasdaq-totalview-itch.md), [itch-message-catalog](../itch-message-catalog.md), [itch-order-and-trade-messages](../itch-order-and-trade-messages.md), [itch-system-and-stock-messages](../itch-system-and-stock-messages.md), [itch-reference-codes](../itch-reference-codes.md), [itch-vs-eobi-comparison](../itch-vs-eobi-comparison.md), [order-book-reconstruction](../order-book-reconstruction.md).
