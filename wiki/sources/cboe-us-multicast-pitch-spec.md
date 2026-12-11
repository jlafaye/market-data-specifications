---
type: source-summary
tags: [cboe, pitch, us-equities]
sources: [raw/Cboe_US_Equities_Options_Multicast_PITCH_Specification.pdf]
spec_version: "v2.41.87, 2026-11-10"
updated: 2026-12-11
---

# Cboe Titanium U.S. Equities/Options Multicast PITCH Specification v2.41.87

- File: `raw/Cboe_US_Equities_Options_Multicast_PITCH_Specification.pdf`, downloaded 2026-12-11 from https://cdn.cboe.com/resources/techspec/technical-specifications-cboe-titanium-u-s-equitiesoptions-multicast-pitch-specification.pdf. Version 2.41.87, November 10, 2026, 118 pages. Copyright Cboe; redistribution restricted (the repo does not commit `raw/`).
- Read: introduction, protocol, framing, GRP/spin overview, message field tables (equities-relevant), message type list, parts of examples. **Skipped**: GRP/Spin message field tables, options-only messages in detail, example hex dumps, address/unit distribution tables (pp.64-100), options trade condition codes, connectivity (pp.102+), revision history.
- A web search also showed an older PDF (v2.41.59) in another Cboe folder; the file ingested is the newest found. Other Cboe specs (TCP Depth of Book PITCH, Summary Depth, Cboe One) are separate and not ingested.
- See [cboe-us-multicast-pitch](../cboe-us-multicast-pitch.md).
