---
created: 2026-06-07T18:06:29 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarycbbfunctions.html
author: 
---

# ILIB_ExtendLibraryCbbFunctions

> ## Excerpt
> Home > ILIB_ExtendLibraryCbbFunctions

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ExtendLibraryCbbFunctions](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarycbbfunctions.html)

外部库复用模块方法

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarycbbfunctions.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ExtendLibraryCbbFunctions extends ILIB_ExtendLibraryFunctions
```

**扩展自：**[ILIB\_ExtendLibraryFunctions](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryfunctions.html)

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarycbbfunctions.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[getList](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarycbbfunctions.getlist.html)|(props: any) => Promise<[ILIB\_ExtendLibrarySearchResult](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchresult.html)<[ILIB\_ExtendLibraryItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryitem.html) & [ILIB\_ExtendLibrarySearchResultDataLine](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibrarysearchresultdataline.html) & { schematics?: Array<{ uuid: string; name: string; updateTime: string; description?: string; }>; pcbs?: Array<{ uuid: string; name: string; updateTime: number; thumb?: string; createTime?: number; creator?: [ILIB\_ExtendLibraryUserIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.html); modifier?: [ILIB\_ExtendLibraryUserIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.html); description?: string; }>; boards?: Array<{ pcbUuid: string; schUuid: string; name: string; }>; sheets?: Array<{ uuid: string; name: string; belongSchematicUuid: string; updateTime: number; thumb?: string; createTime?: number; creator?: [ILIB\_ExtendLibraryUserIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.html); modifier?: [ILIB\_ExtendLibraryUserIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.html); description?: string; }>; }>>|
