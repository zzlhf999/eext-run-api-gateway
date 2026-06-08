---
created: 2026-06-07T18:06:07 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.html
author: 
---

# ILIB_ExtendLibraryClassificationInd

> ## Excerpt
> Home > ILIB_ExtendLibraryClassificationIndex

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ExtendLibraryClassificationIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.html)

> 警告：此 API 现已弃用。
> 
> since EDA v3.2; dropped EDA v3.3

外部库分类索引

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ExtendLibraryClassificationIndex
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.html#%E5%A4%87%E6%B3%A8)

支持外部库使用名称或 UUID 作为分类的唯一 ID 索引

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[primaryClassificationName?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.primaryclassificationname.html)|string|_（可选）_ 一级分类名称|
|[primaryClassificationUuid?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.primaryclassificationuuid.html)|string|_（可选）_ 一级分类 UUID|
|[secondaryClassificationName?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.secondaryclassificationname.html)|string|_（可选）_ 二级分类名称|
|[secondaryClassificationUuid?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.secondaryclassificationuuid.html)|string|_（可选）_ 二级分类 UUID|
