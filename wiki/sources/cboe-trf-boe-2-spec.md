---
type: source-summary
tags: [cboe, boe, trf]
sources: [raw/BATS_Europe_TRF_BOE2_Specification.pdf]
spec_version: "v2.0.40, 2026-03-13"
updated: 2026-12-10
---

# Cboe Titanium Europe TRF Binary Order Entry Specification v2.0.40

- File: `raw/BATS_Europe_TRF_BOE2_Specification.pdf`, downloaded 2026-12-10 from https://cdn.cboe.com/resources/participant_resources/BATS_Europe_TRF_BOE2_Specification.pdf. Title page: "Cboe Titanium Europe TRF Binary Order Entry Specification", Version 2.0.40, 13 March 2026. Last change: added `VenueType` `z` (Other, Excluding Hybrid). Version 2.0 first released 2015-02-10 (Revision History p.79).
- Read: contents, §1-2, §3.1.1 (Login Request V2), §4.1.1 Trade Capture Report V2, §4.1.2 header, §4.2.3 Trade Capture Confirm V2, selected optional fields in §7, §8 reason codes, §9 message types, start of §10, Revision History. **Skipped**: §3.2 and the remaining §4 message tables, §5-6 bitfield maps (pp.36-63), most of §7 (pp.64-72), most of §10 (pp.75-77).
- The file name says BATS Europe but the document is branded Cboe Titanium Europe (rebranded in v2.0.33, 2025-02-10).
- Type of document: trade reporting / order entry, not market data. See [cboe-trf-boe-2](../cboe-trf-boe-2.md).
