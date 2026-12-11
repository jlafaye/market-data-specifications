---
type: source-summary
tags: [cboe, europe, tape]
sources: [raw/Cboe_Europe_RTS_Realtime_Feed_Specification.pdf]
spec_version: "v1.0.7, 2026-02-19"
updated: 2026-12-11
---

# Cboe Titanium Europe Aggregated Depth Feed Specification v1.0.7

- File: `raw/Cboe_Europe_RTS_Realtime_Feed_Specification.pdf`, downloaded 2026-12-11 from https://cdn.cboe.com/resources/participant_resources/Cboe_Europe_RTS_Realtime_Feed_Specification.pdf. Version 1.0.7, 19 February 2026 (first version 1.0.0 on 2026-01-15; renamed from "Real-Time Transparency Feed" in 1.0.5).
- Read in full. Not in sources: the separate delayed (15-minute) transparency feed spec, Kafka credentials/onboarding.
- Identification: the user's "Europe tape (BOTC)" maps to this document; `BOTC` is the segment MIC of the Cboe UK APA. See [cboe-europe-aggregated-depth-feed](../cboe-europe-aggregated-depth-feed.md).
- Flagged: BXE lit MIC (`BATS` in table vs `BATE` in topics); example with Trading System `CLOB` on an `XOFF` trade vs rule that it be blank.
