---
created: 2026-06-07T18:06:20 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysymbolfunctions.html
author: 
---

# ILIB_ExtendLibrarySymbolFunctions

> ## Excerpt
> Home > ILIB_ExtendLibrarySymbolFunctions

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ExtendLibrarySymbolFunctions](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysymbolfunctions.html)

外部库符号方法

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysymbolfunctions.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ExtendLibrarySymbolFunctions extends ILIB_ExtendLibraryFunctions
```

**扩展自：**[ILIB\_ExtendLibraryFunctions](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.html)

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysymbolfunctions.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[getList](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysymbolfunctions.getlist.html)|(props: [ILIB\_ExtendLibrarySearchProperty](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchproperty.html)<{ symbolType?: [ELIB\_SymbolType](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_symboltype.html); }>) => Promise<[ILIB\_ExtendLibrarySearchResult](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchresult.html)<[ILIB\_ExtendLibraryItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitem.html) & [ILIB\_ExtendLibrarySearchResultDataLine](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchresultdataline.html) & { symbolType: [ELIB\_SymbolType](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_symboltype.html); }>>|
|[getSupportedSymbolTypes](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysymbolfunctions.getsupportedsymboltypes.html)|() => Promise<Array<[ELIB\_SymbolType](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_symboltype.html)\>>|获取支持的符号类型|
