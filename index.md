# Finance Wiki Index

> A股证券投资研究 Wiki。财报监控、公告追踪、股票基本面分析。
> Last updated: 2026-05-08 | Total pages: 5 companies + N announcements

## Monitored Companies

- [[600089-tebian-electric]] — 特变电工，**30条年报**，覆盖 2012-2026，30条业绩预告
- [[600790-qingfangcheng]] — 轻纺城，**30条年报**，覆盖 2012-2026，30条业绩预告
- [[600824-yimin-group]] — 益民集团，**30条年报**，覆盖 2012-2026，30条业绩预告
- [[600927-yongan-futures]] — 永安期货，**10条年报**，覆盖 2022-2026，30条业绩预告
- [[601186-china-railway]] — 中国铁建，**30条年报**，覆盖 2012-2026，30条业绩预告

## Quick Stats

| 股票 | 年报总数 | 年报范围 | 业绩预告(5y) |
|------|---------|----------|-------------|
| 600089 特变电工 | 30 | 2012-05-02 ~ 2026-04-15 | 30 |
| 600790 轻纺城 | 30 | 2012-04-17 ~ 2026-04-22 | 30 |
| 600824 益民集团 | 30 | 2012-02-27 ~ 2026-04-27 | 30 |
| 600927 永安期货 | 10 | 2022-04-26 ~ 2026-04-23 | 30 |
| 601186 中国铁建 | 30 | 2012-03-29 ~ 2026-03-30 | 30 |

## Announcements

<!-- 按日期归档的公告记录 -->

## Reports

<!-- 财报分析、年报摘要 -->

## Concepts

- [[cninfo-api-usage]] — 巨潮网 API 使用指南

## Comparisons

- [[sse-monitored-stocks]] — 上交所监控股票总览

## Queries

<!-- 有价值的问答案例 -->

## Data Architecture

```
巨潮网 API (cninfo.com.cn)
    ↓
watch_stock_cninfo.py / fetch_history.py
    ↓
/tmp/cninfo_watch/history/{code}/*.json
    ↓
gen_company_pages.py
    ↓
/opt/data/home/wiki/finance/companies/*.md
```