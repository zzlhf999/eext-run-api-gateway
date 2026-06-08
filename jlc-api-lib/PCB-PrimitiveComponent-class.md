---
created: 2026-06-07T15:31:59 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.html
author: 
---

# PCB_PrimitiveComponent class

> ## Excerpt
> Home > PCB_PrimitiveComponent

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitiveComponent](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.html)

PCB & 封装 / 器件图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitiveComponent implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(component, layer, x, y, rotation, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.create.html)|**_(BETA)_** 创建器件|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.delete.html)|**_(BETA)_** 删除器件|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.get.html)|**_(BETA)_** 获取器件|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.get_1.html)|**_(BETA)_** 获取器件|
|[getAll(layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.getall.html)|**_(BETA)_** 获取所有器件|
|[getAllPinsByPrimitiveId(primitiveId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.getallpinsbyprimitiveid.html)|**_(BETA)_** 获取器件关联的所有焊盘|
|[getAllPrimitiveId(layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.getallprimitiveid.html)|**_(BETA)_** 获取所有器件的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.modify.html)|**_(BETA)_** 修改器件|
|[placeComponentWithMouse(component)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.placecomponentwithmouse.html)|**_(BETA)_** 使用鼠标放置器件|
