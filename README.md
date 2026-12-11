# Market Data Specifications Wiki

A persistent, LLM-maintained wiki about market data specifications: exchange feeds, protocols, message formats, timestamps and conventions. It follows Karpathy's "LLM Wiki" pattern: source documents are read once by Claude and compiled into interlinked markdown, instead of being re-derived from raw PDFs on every question.

Currently covered:

| Spec | Entry page |
|---|---|
| Nasdaq TotalView-ITCH 5.0 | [nasdaq-totalview-itch](wiki/nasdaq-totalview-itch.md) |
| Eurex/Xetra T7 EOBI 8.0 | [eurex-t7-eobi](wiki/eurex-t7-eobi.md) |
| CME MDP 3.0 (overview, SBE headers, trade summary, MBOFD, recovery; schema tables not yet) | [cme-mdp-3-0](wiki/cme-mdp-3-0.md) |
| OPRA Binary Data Recipient Interface 6.4c | [opra-pillar](wiki/opra-pillar.md) |
| Cboe Titanium Europe TRF Binary Order Entry 2.0.40 (trade reporting, not a feed) | [cboe-trf-boe-2](wiki/cboe-trf-boe-2.md) |
| Cboe US Multicast PITCH 2.41.87 (BZX, BYX, EDGX, EDGA equities, plus options) | [cboe-us-multicast-pitch](wiki/cboe-us-multicast-pitch.md) |
| Cboe Europe Aggregated Depth Feed 1.0.7 (European tape over Kafka, incl. BOTC UK APA) | [cboe-europe-aggregated-depth-feed](wiki/cboe-europe-aggregated-depth-feed.md) |
| UTP SIP (UTDF/UQDF) 4.1, Nasdaq-listed consolidated trades and quotes | [utp-sip-data-feed](wiki/utp-sip-data-feed.md) |
| CTA SIP CTS/CQS Pillar 2.11b, NYSE/Arca-listed consolidated trades and quotes | [cta-sip-cts-cqs-pillar](wiki/cta-sip-cts-cqs-pillar.md) |
| SSE market data gateway BINARY/STEP 0.63 (Chinese-language spec) | [sse-mdgw-binary-step](wiki/sse-mdgw-binary-step.md) |
| SZSE market data Binary 1.15 / STEP 1.16 (Chinese-language spec) | [szse-mdgw-binary-step](wiki/szse-mdgw-binary-step.md) |

Cross-feed pages: [timestamp-resolution-comparison](wiki/timestamp-resolution-comparison.md), [us-equities-block-trades-and-rpi](wiki/us-equities-block-trades-and-rpi.md), [itch-vs-eobi-comparison](wiki/itch-vs-eobi-comparison.md), [order-book-reconstruction](wiki/order-book-reconstruction.md). The full catalog is [wiki/index.md](wiki/index.md).

## Layout

```
CLAUDE.md        schema: conventions and the ingest / query / lint workflows (read by Claude Code automatically)
wiki/            LLM-owned pages; index.md = catalog, log.md = append-only history
wiki/sources/    one summary page per ingested source (version, date, pages read and skipped)
raw/             immutable source documents (PDFs, saved HTML); NOT committed to git
bin/qmd          wrapper for local semantic search (see below)
.obsidian/       optional Obsidian settings (the wiki also reads fine on GitHub)
```

Conventions (details in [CLAUDE.md](CLAUDE.md)): one topic per kebab-case file, relative markdown links, frontmatter with `type`, `tags`, `sources`, `spec_version`, `updated`; exact identifiers in `code` with a page citation such as `raw/spec.pdf p.42`; anything not in the sources is marked `TODO: not specified in sources`; ambiguities and contradictions between documents are flagged explicitly.

## Using it with Claude Code

Start Claude Code **from the repo root** so `CLAUDE.md` is loaded; that file is what makes Claude behave as the wiki maintainer.

```sh
git clone git@github.com:jlafaye/market-data-specifications.git
cd market-data-specifications
claude
```

Three operations, all triggered in plain language:

**Query.** Ask a question. Claude reads `wiki/index.md`, then the relevant pages, and answers with citations to wiki pages and underlying sources. Good answers can be filed as `analysis` pages.

> compare timestamp resolution on EOBI and CME feeds
> which of these markets have auction trades?

**Ingest.** Put the source in `raw/` (or give Claude a URL), then ask:

> ingest raw/Some_Spec_v1.2.pdf
> ingest https://example.com/spec.pdf

Claude reads the source (and says which pages it skipped), writes a summary in `wiki/sources/`, creates or updates protocol, message, field, enum and concept pages, then updates `wiki/index.md` and appends to `wiki/log.md`. When a new version of a spec arrives, pages keep a short "Changes vs previous version" section rather than being silently overwritten.

**Lint.** Ask for a health check:

> lint the wiki

Claude reports contradictions, stale versions, orphan pages, missing cross-links, missing pages, uncited fields and gaps, then fixes them with your approval and logs the run.

Because `raw/` is not in git, a fresh clone has the wiki but not the source documents. The `raw/...` citations in pages then point to files you must re-download (each page in `wiki/sources/` records the original URL where there is one). Ingests of new sources work as usual.

## Sample questions

Questions the wiki can already answer (Claude reads `wiki/index.md`, then the relevant pages, and cites them):

**Comparing feeds**
- Compare timestamp resolution across ITCH, EOBI, CME MDP 3.0, OPRA, the SIPs and the Chinese feeds.
- Which of these markets publish auction trades, and how are they flagged?
- How do ITCH and EOBI differ in how you reconstruct an order book?
- Which feeds carry a per-message timestamp, and which only have a packet or block time?

**Message and field detail**
- What does `MatchEventIndicator` (5799) mean in CME MDP 3.0, and how does it relate to `TransactTime`?
- What are the `MatchType` and `MatchSubType` values for auction trades in EOBI?
- How does Cboe PITCH split absolute time between the `Time` message and the per-message `Time offset`?
- What is `BOTC` in the Cboe Europe tape, and which topics carry it?
- How is a trade cancel or correction represented in UTDF and in CTS?

**Detecting specific events**
- How do we detect block trades and retail price improvement in the US equities feeds?
- Which sale conditions mean a trade does not update the consolidated last price?
- How does OPRA signal a locked or crossed market and a new best bid or offer?

**Recovery and operations**
- How do I recover from a gap on EOBI, CME MDP 3.0, Cboe PITCH and OPRA?
- What are the daily start and end times for the OPRA regular and Global Trading Hours sessions?
- How do the SSE and SZSE feeds handle retransmission of snapshots versus tick-by-tick data?

**Gaps and caveats** (the wiki marks anything not in its sources as `TODO: not specified in sources`)
- What is still missing for CME MDP 3.0? (Core schema field tables and template IDs.)
- Where do the specs contradict themselves? (Several pages flag inconsistencies explicitly, for example `SendingTime` accuracy on the CME SBE page.)

Tips: name the feeds you care about, ask for a table when comparing, and ask Claude to "file this as an analysis page" for answers worth keeping (the block-trade/RPI answer is an example). With qmd installed you can also search directly, for example `./bin/qmd query "auction trades"`.

## Using it from another project

To let a Claude Code session in a different repo consult the wiki, add this directory:

```sh
claude --add-dir /path/to/market-data-specifications
```

and tell Claude to look in `market-data-specifications/wiki/` (start at `index.md`). Read-only questions work well this way; run ingests from inside the wiki repo so `CLAUDE.md` applies.

## Semantic search (qmd)

For anything bigger than a few pages, [qmd](https://github.com/tobi/qmd) gives local hybrid search (BM25, vectors, reranking) over `wiki/`. Everything runs locally; the index is a SQLite file under `~/.cache/qmd/`, outside the repo.

Setup once per machine (needs [bun](https://bun.sh)):

```sh
bun install -g @tobilu/qmd
./bin/qmd collection add wiki --name market-data-wiki
./bin/qmd context add qmd://market-data-wiki "LLM-maintained wiki of market data specifications"
./bin/qmd embed
```

`bin/qmd` runs the global install under bun, because Node 20 segfaulted on qmd's native sqlite module on the machine this was built on. The `better-sqlite3` build error printed during install was harmless there. The first `query` downloads the reranker and query-expansion models.

```sh
./bin/qmd query "how does timestamp resolution differ between feeds"   # hybrid + rerank, best quality
./bin/qmd vsearch "auction trades"                                     # semantic only, fast
./bin/qmd search "MatchSubType"                                        # keyword (BM25)
./bin/qmd update && ./bin/qmd embed                                    # re-index after the wiki changes
```

Re-index after every ingest or edit; it is not automatic. Claude can run these through its shell tool, so you can say "use qmd to find ..." in a session. qmd also ships an MCP server (`qmd mcp`) if you want to register it as a tool; that is not configured in this repo.

## Maintaining it

- Never edit `raw/`; add new files instead.
- Prefer asking Claude to change wiki pages, so the index, log and cross-links stay consistent. Manual edits are fine; ask for a lint pass afterwards.
- Propose changes to conventions in `CLAUDE.md` rather than drifting from them.
- Known gaps are listed in the "Open" bullets of [wiki/log.md](wiki/log.md) (for example CME Core schema field tables, OPRA App. B, Cboe bitfield maps).
