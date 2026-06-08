---
created: 2026-06-07T15:32:08 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.html
author: 
---

# PCB_PrimitiveFill class

> ## Excerpt
> Home > PCB_PrimitiveFill

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitiveFill](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.html)

PCB & 封装 / 填充图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitiveFill implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(layer, complexPolygon, net, fillMode, lineWidth, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.create.html)|**_(BETA)_** 创建填充|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.delete.html)|**_(BETA)_** 删除填充|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.get.html)|**_(BETA)_** 获取填充|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.get_1.html)|**_(BETA)_** 获取填充|
|[getAll(layer, net, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.getall.html)|**_(BETA)_** 获取所有填充|
|[getAllPrimitiveId(layer, net, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.getallprimitiveid.html)|**_(BETA)_** 获取所有填充的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivefill.modify.html)|**_(BETA)_** 修改填充|
