# Finance Wiki Log

> Chronological record of all wiki actions. Append-only.

## [2026-05-08] create | Finance Wiki initialized
- Domain: A股证券投资研究 — 财报监控、公告追踪
- Structure: companies/, announcements/, concepts/, comparisons/, queries/
- Schema: `finance/schema.md`

## [2026-05-08] ingest | 5 monitored stocks onboarded
- Created company pages: 特变电工, 永安期货, 益民集团, 中国铁建, 轻纺城
- Total: 30条年报, 2471条业绩预告 tracked
- Source: `/tmp/cninfo_watch/history/{code}/`

## [2026-05-08] fix | 数据修复 — index.json vs JSON 数据不一致
- **问题**：onboard_stock.py 旧脚本先写了空的 index.json，后来的 fetch_history.py 覆盖了真实数据文件但没更新 index.json
- **症状**：wiki 页面显示年报 0 条，但 JSON 文件有 10-30 条
- **诊断**：regen_index.py 重新从实际 JSON 文件计数，发现 600927/601186 的 index.json summary 全为 0
- **修复**：
  1. `regen_index.py` — 从 actual JSON 重新生成 index.json
  2. `gen_company_pages.py` — 读取 JSON 数据生成完整 wiki 页面（含年报列表、业绩预告）
- **结果**：
  - 600927 永安期货: 10条年报(2022-2026) / 30条业绩预告
  - 601186 中国铁建: 30条年报(2012-2026) / 30条业绩预告
  - 所有5个公司 wiki 页面重建完成（含年报表格、最新公告）
- **文件改动**：
  - `/tmp/regen_index.py` (new)
  - `/tmp/gen_company_pages.py` (new)
  - `/opt/data/home/wiki/finance/companies/*.md` (rebuilt × 5)
  - `/opt/data/home/wiki/finance/index.md` (updated)