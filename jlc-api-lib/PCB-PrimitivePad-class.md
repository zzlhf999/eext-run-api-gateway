---
created: 2026-06-07T15:32:26 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.html
author: 
---

# PCB_PrimitivePad class

> ## Excerpt
> Home > PCB_PrimitivePad

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitivePad](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.html)

PCB & 封装 / 焊盘图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitivePad implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(layer, padNumber, x, y, rotation, pad, net, hole, holeOffsetX, holeOffsetY, holeRotation, metallization, padType, specialPad, solderMaskAndPasteMaskExpansion, heatWelding, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.create.html)|创建焊盘|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.delete.html)|**_(BETA)_** 删除焊盘|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.get.html)|**_(BETA)_** 获取焊盘|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.get_1.html)|**_(BETA)_** 获取焊盘|
|[getAll(layer, net, primitiveLock, padType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.getall.html)|**_(BETA)_** 获取所有焊盘|
|[getAllPrimitiveId(layer, net, primitiveLock, padType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.getallprimitiveid.html)|**_(BETA)_** 获取所有焊盘的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepad.modify.html)|**_(BETA)_** 修改焊盘|
