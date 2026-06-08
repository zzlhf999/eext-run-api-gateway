---
created: 2026-06-07T15:32:17 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.html
author: 
---

# PCB_PrimitiveLine class

> ## Excerpt
> Home > PCB_PrimitiveLine

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitiveLine](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.html)

PCB & 封装 / 直线图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitiveLine implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.html#%E5%A4%87%E6%B3%A8)

直线和圆弧线均为导线，对应画布的线条走线和圆弧走线

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(net, layer, startX, startY, endX, endY, lineWidth, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.create.html)|创建直线|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.delete.html)|**_(BETA)_** 删除直线|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.get.html)|**_(BETA)_** 获取直线|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.get_1.html)|**_(BETA)_** 获取直线|
|[getAll(net, layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.getall.html)|**_(BETA)_** 获取所有直线|
|[getAllPrimitiveId(net, layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.getallprimitiveid.html)|**_(BETA)_** 获取所有直线的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveline.modify.html)|**_(BETA)_** 修改直线|
