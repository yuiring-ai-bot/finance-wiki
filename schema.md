# Finance Wiki Schema

## Domain
A股证券投资研究 — 财报监控、公告追踪、股票基本面分析、量化数据积累。

## Conventions
- File names: lowercase, hyphens, no spaces (e.g., `600790-light-textile-city.md`)
- Every wiki page starts with YAML frontmatter
- Use `[[wikilinks]]` to link between pages (minimum 2 outbound links)
- When updating a page, always bump the `updated` date
- Every new page must be added to `index.md`
- Every action must be appended to `log.md`

## Frontmatter
```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: company | announcement | report | concept | comparison | query | monitor
tags: [from taxonomy below]
sources: [raw/...]
confidence: high | medium | low
---
```

## Tag Taxonomy
- **资产类型**: stock, fund, bond, futures, etf
- **财报类别**: annual-report, semi-report, quarterly-report, earnings-forecast
- **公告类型**: disclosure, filing, meeting, dividend, 业绩预告
- **数据来源**: cninfo, eastmoney, wind
- **交易所**: sse, szse, bj
- **行业**: 制造, 地产, 金融, 零售, 基建
- **监控**: monitor, alert, new-disclosure

## Data Source
- **巨潮网 API**: `http://www.cninfo.com.cn/new/hisAnnouncement/query`
- **自动解析**: `cninfo_resolver.py` via `topSearch/detailOfQuery`
- **本地数据**: `/tmp/cninfo_watch/history/{code}/`
- **监控脚本**: `/tmp/cninfo-stock-monitor/scripts/watch_stock_cninfo.py`

## Page Types
| Type | 内容 | 示例 |
|------|------|------|
| company | 股票基本信息 + 财报摘要 | `600790-light-textile-city.md` |
| announcement | 单条公告记录 | 按日期归档到 `announcements/` |
| report | 财报分析/摘要 | `annual-report-2025-analysis.md` |
| concept | 概念/术语解释 | `cninfo-api-explained.md` |
| comparison | 跨股票对比 | `sse-monitored-stocks-comparison.md` |
| query | 有价值的查询结果 | 跨 Wiki 问答案 |

## Cross-Wiki Links
Finance Wiki 可链接到主 Wiki 中的相关概念：
- `[[transformer]]` — 可用于财报 NLP 分析
- `[[self-attention]]` — 文本信息抽取技术
- `[[fine-tuning]]` — 财报公告情感分析模型

## Update Policy
1. 新公告 → 更新对应 company 页面
2. 年报发布季 → 创建年度财报对比页
3. 新股票录入 → 创建 company 页面 + 更新 index.md