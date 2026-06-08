---
created: 2026-06-07T18:05:12 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.html
author: 
---

# ILIB_ClassificationIndex interface

> ## Excerpt
> Home > ILIB_ClassificationIndex

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ClassificationIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.html)

> 警告：此 API 现已弃用。
> 
> since EDA v3.2; dropped EDA v3.3

分类索引

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ClassificationIndex
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.html#%E5%A4%87%E6%B3%A8)

本分类索引用于索引指定库内的分类，其中库 UUID 和库类型仅作针对于本索引的识别用途，防止将不同库内的索引互相引用从而引发错误

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[libraryType](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.librarytype.html)|[ELIB\_LibraryType](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_librarytype.html)|库类型|
|[libraryUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.libraryuuid.html)|string|库 UUID|
|[primaryClassificationUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.primaryclassificationuuid.html)|string|一级分类 UUID|
|[secondaryClassificationUuid?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.secondaryclassificationuuid.html)|string|_（可选）_ 二级分类 UUID|
