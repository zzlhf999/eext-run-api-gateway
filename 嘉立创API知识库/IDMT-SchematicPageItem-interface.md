---
created: 2026-06-07T15:23:18 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.html
author: 
---

# IDMT_SchematicPageItem interface

> ## Excerpt
> Home > IDMT_SchematicPageItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IDMT\_SchematicPageItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.html)

原理图图页属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface IDMT_SchematicPageItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[itemType](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.itemtype.html)|`readonly`|[EDMT\_ItemType.SCHEMATIC\_PAGE](https://prodocs.lceda.cn/cn/api/reference/pro-api.edmt_itemtype.html)|项目类型|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.name.html)|string|原理图图页名称|
|[parentSchematicUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.parentschematicuuid.html)|string|所属原理图 UUID|
|[showTitleBlock](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.showtitleblock.html)|boolean|是否显示明细表|
|[titleBlockData](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.titleblockdata.html)|{ \[key: string\]: { showTitle: boolean; showValue: boolean; value: any; }; }|明细表数据|
|[uuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicpageitem.uuid.html)|string|原理图图页 UUID|
