---
created: 2026-06-07T18:05:50 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitem.html
author: 
---

# ILIB_ExtendLibraryItem interface

> ## Excerpt
> Home > ILIB_ExtendLibraryItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ExtendLibraryItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitem.html)

外部库元素

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ExtendLibraryItem extends ILIB_ExtendLibraryItemIndex
```

**扩展自：**[ILIB\_ExtendLibraryItemIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitemindex.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitem.html#%E5%A4%87%E6%B3%A8)

此处需要传递 `url` 或 `data` 字段，如若同时传入，则取 `data` 的数据，忽略 `url` 字段

如若仅传入 `url` 字段，将会对其发起请求并尝试获取其库文件

`data` 的数据可为 Blob 格式或 DataURL 格式

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[data?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitem.data.html)|string|Blob|
|[url?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitem.url.html)|string|_（可选）_ 库文件地址|
