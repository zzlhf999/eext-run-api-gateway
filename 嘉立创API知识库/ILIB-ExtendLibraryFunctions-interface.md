---
created: 2026-06-07T18:06:10 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.html
author: 
---

# ILIB_ExtendLibraryFunctions

> ## Excerpt
> Home > ILIB_ExtendLibraryFunctions

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ExtendLibraryFunctions](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.html)

外部库方法

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ExtendLibraryFunctions
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[getClassificationTree](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.getclassificationtree.html)|() => Promise<Array<{ name: string; uuid?: string; children?: Array<{ name: string; uuid?: string; }>|undefined; }>>|
|[getDetail](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.getdetail.html)|(uuid: string) => Promise<any>|获取详细信息|
|[getList](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.getlist.html)|(props: [ILIB\_ExtendLibrarySearchProperty](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.html)<any>) => Promise<[ILIB\_ExtendLibrarySearchResult](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchresult.html)<any>>|获取列表|
