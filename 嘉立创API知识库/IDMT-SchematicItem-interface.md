---
created: 2026-06-07T15:23:14 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.html
author: 
---

# IDMT_SchematicItem interface

> ## Excerpt
> Home > IDMT_SchematicItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IDMT\_SchematicItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.html)

原理图属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface IDMT_SchematicItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[cbbSymbol?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.cbbsymbol.html)|[ILIB\_SymbolItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_symbolitem.html)|_（可选）_ 复用模块原理图关联的模块符号|
|[itemType](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.itemtype.html)|`readonly`|[EDMT\_ItemType.SCHEMATIC](https://prodocs.lceda.cn/cn/api/reference/pro-api.edmt_itemtype.html)|[EDMT\_ItemType.CBB\_SCHEMATIC](https://prodocs.lceda.cn/cn/api/reference/pro-api.edmt_itemtype.html)|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.name.html)|string|原理图名称|
|[page](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.page.html)|Array<[IDMT\_SchematicPageItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.html)\>|下属原理图图页|
|[parentBoardName?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.parentboardname.html)|string|_（可选）_ 所属板子名称|
|[parentProjectUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.parentprojectuuid.html)|string|所属工程 UUID|
|[uuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.uuid.html)|string|原理图 UUID|
