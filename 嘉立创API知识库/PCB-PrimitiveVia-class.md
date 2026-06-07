---
created: 2026-06-07T15:32:55 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.html
author: 
---

# PCB_PrimitiveVia class

> ## Excerpt
> Home > PCB_PrimitiveVia

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitiveVia](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.html)

PCB & 封装 / 过孔图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitiveVia implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(net, x, y, holeDiameter, diameter, viaType, designRuleBlindViaName, solderMaskExpansion, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.create.html)|创建过孔|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.delete.html)|**_(BETA)_** 删除过孔|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.get.html)|**_(BETA)_** 获取过孔|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.get_1.html)|**_(BETA)_** 获取过孔|
|[getAll(net, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.getall.html)|**_(BETA)_** 获取所有过孔|
|[getAllPrimitiveId(net, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.getallprimitiveid.html)|**_(BETA)_** 获取所有过孔图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivevia.modify.html)|**_(BETA)_** 修改过孔|
