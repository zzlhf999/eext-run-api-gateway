---
created: 2026-06-07T18:03:36 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.html
author: 
---

# LIB_Symbol class

> ## Excerpt
> Home > LIB_Symbol

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [LIB\_Symbol](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.html)

综合库 / 符号类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class LIB_Symbol
```

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[copy(symbolUuid, libraryUuid, targetLibraryUuid, targetClassification, newSymbolName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.copy.html)|**_(BETA)_** 复制符号|
|[create(libraryUuid, symbolName, classification, symbolType, description)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.create.html)|**_(BETA)_** 创建符号|
|[delete(symbolUuid, libraryUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.delete.html)|**_(BETA)_** 删除符号|
|[get(symbolUuid, libraryUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.get.html)|**_(BETA)_** 获取符号的所有属性|
|[getRenderImage(source)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.getrenderimage.html)|**_(BETA)_** 获取符号渲染图|
|[modify(symbolUuid, libraryUuid, symbolName, classification, description)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.modify.html)|**_(BETA)_** 修改符号|
|[openInEditor(symbolUuid, libraryUuid, splitScreenId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.openineditor.html)|**_(BETA)_** 在编辑器打开文档|
|[search(key, libraryUuid, classification, symbolType, itemsOfPage, page)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.search.html)|**_(BETA)_** 搜索符号|
|[updateDocumentSource(symbolUuid, libraryUuid, documentSource)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_symbol.updatedocumentsource.html)|**_(BETA)_** 更新符号的文档源码|
