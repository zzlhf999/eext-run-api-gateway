---
created: 2026-06-07T18:06:33 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrary3dmodelfunctions.html
author: 
---

# ILIB_ExtendLibrary3DModelFunctions

> ## Excerpt
> Home > ILIB_ExtendLibrary3DModelFunctions

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ExtendLibrary3DModelFunctions](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrary3dmodelfunctions.html)

外部库 3D 模型方法

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrary3dmodelfunctions.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ExtendLibrary3DModelFunctions extends ILIB_ExtendLibraryFunctions
```

**扩展自：**[ILIB\_ExtendLibraryFunctions](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.html)

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrary3dmodelfunctions.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[getList](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrary3dmodelfunctions.getlist.html)|(props: [ILIB\_ExtendLibrarySearchProperty](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.html)<{}>) => Promise<[ILIB\_ExtendLibrarySearchResult](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchresult.html)<[ILIB\_ExtendLibraryItemIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitemindex.html) & [ILIB\_ExtendLibrarySearchResultDataLine](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchresultdataline.html) & { modelType: 'step'; }>>|
