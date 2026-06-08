---
created: 2026-06-07T18:05:45 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitemindex.html
author: 
---

# ILIB_ExtendLibraryItemIndex

> ## Excerpt
> Home > ILIB_ExtendLibraryItemIndex

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ExtendLibraryItemIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitemindex.html)

外部库元素索引

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitemindex.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ExtendLibraryItemIndex
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitemindex.html#%E5%A4%87%E6%B3%A8)

支持外部库使用名称或 UUID 作为元素的唯一 ID 索引

正常情况下，希望每个库都拥有 UUID，但可能部分系统开发时不存在 UUID 字段（或可以做类似用途的字段）

此处仅传入 `name` 字段时，将把 `name` 做唯一 ID 用途，不可有重名的数据

如若传入 `uuid` 和 `name` 字段，则只有 `uuid` 不可重复

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitemindex.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitemindex.name.html)|string|库名称|
|[uuid?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitemindex.uuid.html)|string|_（可选）_ 库 UUID|
