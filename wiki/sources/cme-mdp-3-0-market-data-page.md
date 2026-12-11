---
type: source-summary
tags: [cme, mdp3, overview]
sources: [raw/cme-mdp-3-0-market-data.html]
spec_version: "not stated on page"
updated: 2026-12-10
---

# CME MDP 3.0 Market Data (Confluence overview page)

- URL: https://cmegroupclientsite.atlassian.net/wiki/spaces/EPICSANDBOX/pages/457219613/CME+MDP+3.0+Market+Data
- Retrieved 2026-12-10 with anonymous access (page warns "some content might be blocked"). Raw HTML copy: `raw/cme-mdp-3-0-market-data.html` (4.5 MB, the Confluence page shell).
- Publication/effective date and version: TODO: not specified in sources.
- **Coverage caveat:** the content was read through a fetch tool that truncated the page after the "Recovery Services for Market Data on Google Pub/Sub - SBE" row. Sections 2-4 (BrokerTec, BrokerTec Chicago, EBS) and the tail were not read. The per-row availability marks in the feature matrix are images and were not read reliably.
- This is a service/feature overview, not a message spec. It contains **no timestamp details** (`SendingTime`, `TransactTime` etc. are not mentioned); those are expected on the child pages, notably "MDP 3.0 - Message Specification" and "MDP 3.0 - Simple Binary Encoding". See [cme-mdp-3-0](../cme-mdp-3-0.md).

Pages created/updated from this source: [cme-mdp-3-0](../cme-mdp-3-0.md).
