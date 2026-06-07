---
created: 2026-06-07T18:06:14 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarydevicefunctions.html
author: 
---

# ILIB_ExtendLibraryDeviceFunctions

> ## Excerpt
> Home > ILIB_ExtendLibraryDeviceFunctions

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ExtendLibraryDeviceFunctions](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarydevicefunctions.html)

外部库器件方法

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarydevicefunctions.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ExtendLibraryDeviceFunctions extends ILIB_ExtendLibraryFunctions
```

**扩展自：**[ILIB\_ExtendLibraryFunctions](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.html)

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarydevicefunctions.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[getList](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarydevicefunctions.getlist.html)|(props: [ILIB\_ExtendLibrarySearchProperty](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.html)<{ attributes?: { \[key: string\]: string; }; symbolType?: [ELIB\_SymbolType](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_symboltype.html); }>) => Promise<[ILIB\_ExtendLibrarySearchResult](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchresult.html)<[ILIB\_ExtendLibraryItemIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitemindex.html) & { classification?: [ILIB\_ExtendLibraryClassificationIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryclassificationindex.html)|
|[getSupportedPreviewTypes](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarydevicefunctions.getsupportedpreviewtypes.html)|() => Promise<Array<[ELIB\_PreviewType](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_previewtype.html)\>>|获取支持的预览类型|
|[getSupportedSymbolTypes](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarydevicefunctions.getsupportedsymboltypes.html)|() => Promise<Array<[ELIB\_SymbolType](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_symboltype.html)\>>|获取支持的符号类型|
