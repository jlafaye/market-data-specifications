---
type: source-summary
tags: [sse, china]
sources: [raw/SSE_IS120_BINARY_Interface_Spec_v0.63.pdf, raw/SSE_IS120_STEP_Interface_Spec_v0.63.pdf]
spec_version: "BINARY v0.63 (2026-09-18), STEP v0.63 (2026-07-31)"
updated: 2026-12-11
---

# SSE IS120 Market Data Gateway interface specifications

- `raw/SSE_IS120_BINARY_Interface_Spec_v0.63.pdf` (41 pp, Sept 2026) from https://www.sse.com.cn/services/tradingtech/data/c/10832588/files/03ec823b9825422ba4c74e2f5cb3c42e.pdf, and `raw/SSE_IS120_STEP_Interface_Spec_v0.63.pdf` (37 pp, July 2026) from https://www.sse.com.cn/services/tradingtech/development/c/10827382/files/d32843564c414bd1b31d5daf016eab44.pdf. Downloaded 2026-12-11. Titles: "IS120 上海证券交易所行情网关 BINARY / STEP 数据接口规范 0.63 版".
- **Language:** Chinese only; no English edition found. All wiki text is my translation; identifiers are quoted verbatim.
- Read: BINARY §1-2 (all), STEP front matter, session and header sections. **Skipped**: BINARY §3 (received files) and §4 (forwarded data), appendix; most of STEP's application messages (mirror BINARY).
- Both volumes refer to a separate "行情网关技术指引及接口开发指南" (technical guide), not in sources.
- Revision dates for the two volumes differ (0.63 on 2026-09-18 vs 2026-07-31); the STEP volume's last change entry carries `MsgType=M101` in its text although STEP uses `h` for market status (apparent copy from BINARY; flagged).
- See [sse-mdgw-binary-step](../sse-mdgw-binary-step.md).
