---
created: 2026-06-07T15:32:36 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.html
author: 
---

# PCB_PrimitivePour class

> ## Excerpt
> Home > PCB_PrimitivePour

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitivePour](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.html)

PCB & 封装 / 覆铜边框图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitivePour implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(net, layer, complexPolygon, pourFillMethod, preserveSilos, pourName, pourPriority, lineWidth, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.create.html)|**_(BETA)_** 创建覆铜边框|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.delete.html)|**_(BETA)_** 删除覆铜边框|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.get.html)|**_(BETA)_** 获取覆铜边框|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.get_1.html)|**_(BETA)_** 获取覆铜边框|
|[getAll(net, layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.getall.html)|**_(BETA)_** 获取所有覆铜边框图元|
|[getAllPrimitiveId(net, layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.getallprimitiveid.html)|**_(BETA)_** 获取所有覆铜边框的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepour.modify.html)|**_(BETA)_** 修改覆铜边框|
