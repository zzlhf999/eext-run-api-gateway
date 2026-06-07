---
created: 2026-06-07T15:32:12 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.html
author: 
---

# PCB_PrimitiveImage class

> ## Excerpt
> Home > PCB_PrimitiveImage

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitiveImage](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.html)

PCB & 封装 / 图像图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitiveImage implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(x, y, complexPolygon, layer, width, height, rotation, horizonMirror, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.create.html)|创建图像|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.delete.html)|**_(BETA)_** 删除图像|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.get.html)|**_(BETA)_** 获取图像|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.get_1.html)|**_(BETA)_** 获取图像|
|[getAll(layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.getall.html)|**_(BETA)_** 获取所有图像|
|[getAllPrimitiveId(layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.getallprimitiveid.html)|**_(BETA)_** 获取所有图像的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveimage.modify.html)|**_(BETA)_** 修改图像|
