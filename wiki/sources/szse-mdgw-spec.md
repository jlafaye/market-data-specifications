---
type: source-summary
tags: [szse, china]
sources: [raw/SZSE_Binary_Market_Data_Interface_Spec_v1.15.pdf, raw/SZSE_STEP_Market_Data_Interface_Spec_v1.16.pdf]
spec_version: "Binary Ver1.15 (2023-09), STEP Ver1.16 (2024-05)"
updated: 2026-12-11
---

# SZSE Binary and STEP market data interface specifications

- `raw/SZSE_Binary_Market_Data_Interface_Spec_v1.15.pdf` (40 pp) from https://www.szse.cn/marketServices/technicalservice/interface/P020230913351492727127.pdf, and `raw/SZSE_STEP_Market_Data_Interface_Spec_v1.16.pdf` (47 pp) from https://www.szse.cn/marketServices/technicalservice/interface/P020240531618144293021.pdf. Downloaded 2026-12-11.
- **Language:** Chinese only (no English edition found; SZSE's English data services page only gives an overview). Wiki text is my translation.
- **Version check:** these were the newest *market data* versions I found by search; an older Binary Ver1.12 (2022) also exists. The SZSE "Binary 交易数据接口规范" Ver1.32 (trading) and "数据文件交换接口规范" (file exchange) turned up in searches; they are other documents and were not ingested. The latest official version should be confirmed on szse.cn.
- Read: Binary §1-5 including channel/message tables and data dictionary; extension-field sections 4.5.4.x only skimmed. STEP: front matter, encoding and time types only.
- Not in sources: the SZSE multicast distribution protocol document ("深圳证券交易所组播行情数据分发协议") and the interface usage guide that lists channel codes.
- See [szse-mdgw-binary-step](../szse-mdgw-binary-step.md).
