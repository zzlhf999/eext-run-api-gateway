---
created: 2026-06-07T15:23:03 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_pcbitem.html
author: 
---

# IDMT_PcbItem interface

> ## Excerpt
> Home > IDMT_PcbItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IDMT\_PcbItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_pcbitem.html)

PCB 属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_pcbitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface IDMT_PcbItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_pcbitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[itemType](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_pcbitem.itemtype.html)|`readonly`|[EDMT\_ItemType.PCB](https://prodocs.lceda.cn/cn/api/reference/pro-api.edmt_itemtype.html)|[EDMT\_ItemType.CBB\_PCB](https://prodocs.lceda.cn/cn/api/reference/pro-api.edmt_itemtype.html)|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_pcbitem.name.html)|string|PCB 名称|
|[parentBoardName?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_pcbitem.parentboardname.html)|string|_（可选）_ 所属板子名称|
|[parentProjectUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_pcbitem.parentprojectuuid.html)|string|所属工程 UUID|
|[uuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_pcbitem.uuid.html)|string|PCB UUID|
