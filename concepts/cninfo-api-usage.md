---
title: "巨潮网 API 使用指南"
created: 2026-05-08
updated: 2026-05-08
type: concept
tags: [concept, cninfo, api, disclosure]
sources: []
---

# 巨潮网 API 使用指南

## 概述

巨潮网（www.cninfo.com.cn）是A股指定信息披露平台，提供公开 API 查询上市公司公告。

## 核心 API

### 查询公告历史

```
POST http://www.cninfo.com.cn/new/hisAnnouncement/query
```

**必需参数**：

| 参数 | 说明 | 示例 |
|------|------|------|
| `stock` | 股票代码,orgId（逗号分隔） | `600089,gssh0600089` |
| `tabName` | 固定值 | `fulltext` |
| `pageSize` | 每页数量 | `50` |
| `pageNum` | 页码 | `1` |

**可选参数**：

| 参数 | 说明 | 示例 |
|------|------|------|
| `category` | 公告类型代码 | `category_ndbg_szsh` |
| `column` | 交易所 | `sse` / `szse` |
| `plate` | 板块 | `sh` / `sz` |

### 自动解析 orgId

通过 `topSearch/detailOfQuery` API 自动获取任意股票的 orgId：

```
POST http://www.cninfo.com.cn/new/information/topSearch/detailOfQuery
```

参数：`keyWord=股票代码`

返回：包含 `orgId`、`plate`、`category` 等字段。

## 公告类型代码

| category | 含义 |
|----------|------|
| `category_ndbg_szsh` | 年度报告 |
| `category_bndbg_szsh` | 半年度报告 |
| `category_jdbg_szsh` | 季度报告 |
| `category_yjygjxz` | 业绩预告/快报 |
| `category_gddh` | 股东大会 |
| `category_yjpxgjztss` | 业绩快报 |
| `category_szqy` | 上市券商 |
| `category_rzrq` | 融资融券 |

## orgId 格式规则

| 股票类型 | 前缀 | 示例 |
|---------|------|------|
| 上交所普通 | `gssh0` | `600089` → `gssh0600089` |
| 深交所普通 | `gssz0` | `000001` → `gssz0000001` |
| 期货公司 | `gfbj` | `600927` → `gfbj0833840` |
| 央企特殊 | 纯数字 | `601186` → `9900004347` |

> ⚠️ 部分股票的 orgId 不是标准格式，必须通过 `topSearch/detailOfQuery` API 查询获取。

## 数据局限性

- 历史年报最早一般到 **2011 年左右**
- 1990s~2010 的早期年报可能未收录
- 巨潮网覆盖上交所和深交所主板，北交所部分覆盖

## 链接

- [[600089-特变电工]] — API 使用示例
- [[sse-monitored-stocks]] — 监控股票总览
- [[cninfo-resolver]] — orgId 自动解析模块