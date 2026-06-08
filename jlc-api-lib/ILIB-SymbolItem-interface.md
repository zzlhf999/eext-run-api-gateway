---
created: 2026-06-07T18:06:56 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.html
author: 
---

# ILIB_SymbolItem interface

> ## Excerpt
> Home > ILIB_SymbolItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_SymbolItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.html)

符号属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_SymbolItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[cbbUuid?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.cbbuuid.html)|string|_（可选）_ 所属复用模块 UUID，仅复用模块符号存在该属性|
|[classification?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.classification.html)|[ILIB\_ClassificationIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.html)|Array<string>|
|[description?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.description.html)|string|_（可选）_ 描述|
|[libraryType](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.librarytype.html)|`readonly`|[ELIB\_LibraryType.SYMBOL](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_librarytype.html)|库类型|
|[libraryUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.libraryuuid.html)|string|所属库 UUID|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.name.html)|string|符号名称|
|[subPartNames](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.subpartnames.html)|\[\]|子部件名称数组|
|[type](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.type.html)|[ELIB\_SymbolType](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_symboltype.html)|符号类型|
|[uuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.uuid.html)|string|符号 UUID|
