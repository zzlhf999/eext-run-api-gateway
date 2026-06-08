---
created: 2026-06-07T15:22:38 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.html
author: 
---

# IDMT_BoardItem interface

> ## Excerpt
> Home > IDMT_BoardItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IDMT\_BoardItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.html)

板子属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface IDMT_BoardItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[itemType](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.itemtype.html)|`readonly`|[EDMT\_ItemType.BOARD](https://prodocs.lceda.cn/cn/api/reference/pro-api.edmt_itemtype.html)|项目类型|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.name.html)|string|板子名称|
|[parentProjectUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.parentprojectuuid.html)|string|所属工程 UUID|
|[pcb](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.pcb.html)|[IDMT\_PcbItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_pcbitem.html)|下属 PCB|
|[schematic](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.schematic.html)|[IDMT\_SchematicItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.html)|下属原理图|
