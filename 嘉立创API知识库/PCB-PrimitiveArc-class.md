---
created: 2026-06-07T15:31:50 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.html
author: 
---

# PCB_PrimitiveArc class

> ## Excerpt
> Home > PCB_PrimitiveArc

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitiveArc](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.html)

PCB & 封装 / 圆弧线图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitiveArc implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.html#%E5%A4%87%E6%B3%A8)

直线和圆弧线均为导线，对应画布的线条走线和圆弧走线

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(net, layer, startX, startY, endX, endY, arcAngle, lineWidth, interactiveMode, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.create.html)|**_(BETA)_** 创建圆弧线|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.delete.html)|**_(BETA)_** 删除圆弧线|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.get.html)|**_(BETA)_** 获取圆弧线|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.get_1.html)|**_(BETA)_** 获取圆弧线|
|[getAll(net, layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.getall.html)|**_(BETA)_** 获取所有圆弧线|
|[getAllPrimitiveId(net, layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.getallprimitiveid.html)|**_(BETA)_** 获取所有圆弧线的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivearc.modify.html)|**_(BETA)_** 修改圆弧线|
