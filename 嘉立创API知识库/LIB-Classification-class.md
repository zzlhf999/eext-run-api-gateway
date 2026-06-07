---
created: 2026-06-07T18:03:26 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.html
author: 
---

# LIB_Classification class

> ## Excerpt
> Home > LIB_Classification

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [LIB\_Classification](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.html)

综合库 / 库分类索引类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class LIB_Classification
```

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[createPrimary(libraryUuid, libraryType, primaryClassificationName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.createprimary.html)|**_(BETA)_** 创建一级分类|
|[createSecondary(libraryUuid, libraryType, primaryClassificationUuid, secondaryClassificationName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.createsecondary.html)|**_(BETA)_** 创建二级分类|
|[deleteByIndex(classificationIndex)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.deletebyindex.html)|**_(BETA)_** 删除指定索引的分类|
|[deleteByUuid(libraryUuid, classificationUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.deletebyuuid.html)|**_(BETA)_** 删除指定 UUID 的分类|
|[getAllClassificationTree(libraryUuid, libraryType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.getallclassificationtree.html)|**_(BETA)_** 获取所有分类信息组成的树|
|[getIndexByName(libraryUuid, libraryType, primaryClassificationName, secondaryClassificationName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.getindexbyname.html)|**_(BETA)_** 获取指定名称的分类的分类索引|
|[getNameByIndex(classificationIndex)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.getnamebyindex.html)|**_(BETA)_** 获取指定索引的分类的名称|
|[getNameByUuid(libraryUuid, libraryType, primaryClassificationUuid, secondaryClassificationUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_classification.getnamebyuuid.html)|**_(BETA)_** 获取指定 UUID 的分类的名称|
