---
type: protocol
tags: [opra, options, us-options, multicast, consolidated]
sources: [raw/OPRA_Pillar_Output_Specification.pdf]
spec_version: "OPRA Binary Data Recipient Interface Specification v6.4c (block version 6), 2026-11-16"
updated: 2026-12-10
---

# OPRA (Pillar) binary output feed

Source: `raw/OPRA_Pillar_Output_Specification.pdf` (85 pp; sections 1-7 and Appendices A, C, E read; Appendix B traffic distribution tables and section 8 "field appearances" skipped). Message formats: [opra-messages](opra-messages.md). Source summary: [opra-pillar-output-spec-6-4c](sources/opra-pillar-output-spec-6-4c.md).

OPRA is the **consolidated** US listed-options feed: SIAC (processor) merges messages from all participant exchanges, computes the BBO, and multicasts it on numbered lines. It is quote/trade based (no order book, no order-level data), unlike [nasdaq-totalview-itch](nasdaq-totalview-itch.md) or [eurex-t7-eobi](eurex-t7-eobi.md).

## Transport and framing (§3, pp.11-16)
- One **transmission block** per IP multicast packet: Block Header (21) + Block Data (variable) + optional Block Pad Byte (1, `0x00`, added only when the block length is odd). Max 1,000 bytes per block (§3.01).
- Block Data = one or more messages. Categories `C` (Administrative) and `H` (Control) are each sent alone in a block (§3.02).
- Numbers: 1/2/4/8-byte binary integers, **big-endian** (network order); unused numeric = `0x00`; negatives 2's complement; prices non-negative up to 8 digits (§3.04). ASCII fields are digits, letters or space.
- Real-time production data is delivered as two redundant multicast streams; retransmission on two redundant retransmission streams; separate after-hours playback feed (§2 p.10).
- Lines: regular session 1-96, GTH lines 201-204, series-mapping line 220 (§6.07, App. C). Symbol-to-line distribution is in Appendix B (not ingested) and since v6.3 is dynamic (nightly rebalancing, Series Mapping Message).

### Block Header (21 bytes, §3.05 pp.13-15)
| Field | Bytes | Notes |
|---|---|---|
| Version | 1 | `6` |
| Block Size | 2 | whole block incl. header/pad |
| Data Feed Indicator | 1 | ASCII `O` |
| Retransmission Indicator | 1 | space = original, `V` = retransmitted |
| Session Indicator | 1 | `0x00` regular; GTH: `X` on OPRA-generated messages, `0x01`-`0x05` = Mon-Fri trade day on participant messages |
| Block Sequence Number | 4 | uInt32; sequence number of the first message in the block, later messages implicitly numbered; rolls over after 4,294,967,295 to 1 |
| Messages In Block | 1 | |
| Block Timestamp | 8 | see Timestamps section below |
| Block Checksum | 2 | low 16 bits of the 32-bit sum of all block bytes excluding this field |

Sequence number rules (§3.05.6): per line, reset to zero at start of day; Start of Day (`H`/`C`) carries 0; End of Day carries highest + 1; Line Integrity (`H`/`N`) carries the sequence number of the last transmitted message (MSN not incremented); Reset Block Sequence Number (`H`/`K`) carries the value the counter is reset to (greater than the highest sent, or 1 after rollover, same-site recovery or DR activation).

### Timestamps
- **Only one time field exists in the feed: the 8-byte Block Timestamp** (§3.05.8 p.15): first 4 bytes = seconds since 1970-01-01 00:00:00 UTC, next 4 bytes = nanosecond part. Meaning: "the time that processing a block of messages is completed". On retransmissions it holds the time the first message in the block was originally processed.
- The spec "recommends" showing it as `HH:MM:SS.mmmmmm` ET when communicating with OPRA (i.e. microsecond display); the field itself carries nanoseconds. TODO: not specified in sources: clock source, accuracy, or whether the nanosecond part is truly populated at ns granularity.
- Individual messages carry **no** timestamp (message header: Participant ID, Category, Type, Indicator, Transaction ID (reserved, ignore), Participant Reference Number (optional, may be 0)). Participants' own event times are not disseminated.
- v4.3 (2020-08-06) "Removed Time Beacon from all sections" (Document History p.4).

## Retransmission (§3.06)
Requested over TCP via IGN (formerly SFTI) to the Automated Retransmission Facility with user id/password, line and sequence numbers; replayed on the retransmission multicast streams at a lower rate, blocks flagged `V`; Block Sequence Number carries the sequence number of the first retransmitted message. `H`/`C` (Start of Day) and `H`/`N` (Line Integrity) are never retransmitted. Requests are accepted after Start of Day. Recipients must ignore retransmitted messages they did not request.

## Failure recovery (§1.02-1.03)
Dual-site (primary/DR). On input-gateway failure Zero Quotes (price 0, size 0) are published for all participants/symbols; no data loss, retransmission possible. On Session Cold Restart: output block sequence reset to 1 with `H`/`K`, Zero Quotes published, **NBBO not persisted**, pre-restart messages cannot be retransmitted. On DR activation: `H`/`K` reset to 1 (possibly several, each +1) followed by `H`/`P` (DR Data Center Activation).

## Daily schedule (App. C, ET, approximate)
Regular session: Start of Day and Series Mapping 01:30; Open Interest 06:30; Indicative Value quotes (type `I`) allowed from 16:15; End of Day 18:05; test traffic 18:15-23:00. GTH: Start of Day 19:45 (previous day), End of Day 11:35; GTH test 16:30-18:30. (Note: GTH session end time changed 9:15 to 9:25 in v6.2i; sessions start Sunday 8:15 pm per §3.05.5.)

## Version history highlights (Document History pp.4-7)
- 5.0 (2020-12-16): block version 5 to 6, Block Sequence Number carries Message Sequence Number, Line Integrity interval 60 s to 10 s, Control messages made header-only, test cycles before SOD eliminated.
- 6.0 (2021): Extended Session replaced by Global Trading Hours.
- 6.3 (2026-02-06): nightly dynamic symbol rebalancing, new Series Mapping Message (`R`/`A`) and Series Mapping File.
- 6.4 (2026-06-22): Trading Session Identifier added to Equity and Index Last Sale.
- Participants added over time: MIAX PEARL (2.4), EMERALD (2.9), MEMX (6.2a), MIAX Sapphire (6.2e), IEX and MX2 (6.3a).

Related: [opra-messages](opra-messages.md), [timestamp-resolution-comparison](timestamp-resolution-comparison.md), [nasdaq-totalview-itch](nasdaq-totalview-itch.md), [eurex-t7-eobi](eurex-t7-eobi.md), [cme-mdp-3-0](cme-mdp-3-0.md).
