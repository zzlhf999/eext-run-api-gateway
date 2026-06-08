---
created: 2026-06-07T15:32:30 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.html
author: 
---

# PCB_PrimitivePolyline class

> ## Excerpt
> Home > PCB_PrimitivePolyline

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitivePolyline](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.html)

PCB & 封装 / 折线图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitivePolyline implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(net, layer, polygon, lineWidth, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.create.html)|创建折线|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.delete.html)|**_(BETA)_** 删除折线|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.get.html)|**_(BETA)_** 获取折线|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.get_1.html)|**_(BETA)_** 获取折线|
|[getAll(net, layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.getall.html)|**_(BETA)_** 获取所有折线|
|[getAllPrimitiveId(net, layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.getallprimitiveid.html)|**_(BETA)_** 获取所有折线的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivepolyline.modify.html)|**_(BETA)_** 修改折线|
