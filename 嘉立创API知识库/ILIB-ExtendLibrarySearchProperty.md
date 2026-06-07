---
created: 2026-06-07T18:05:53 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.html
author: 
---

# ILIB_ExtendLibrarySearchProperty

> ## Excerpt
> Home > ILIB_ExtendLibrarySearchProperty

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ExtendLibrarySearchProperty](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.html)

外部库搜索参数

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ExtendLibrarySearchProperty<T>
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[page?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.page.html)|number|_（可选）_ 页数|
|[pageSize?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.pagesize.html)|number|_（可选）_ 单页条目数|
|[query](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.query.html)|T & { wd?: string; listByTitles?: Array<string>; classification?: [ILIB\_ExtendLibraryClassificationIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.html)|Array<string>; }|
