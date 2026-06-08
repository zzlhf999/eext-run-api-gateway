---
created: 2026-06-07T15:32:03 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.html
author: 
---

# PCB_PrimitiveDimension class

> ## Excerpt
> Home > PCB_PrimitiveDimension

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitiveDimension](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.html)

PCB & 封装 / 尺寸标注图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitiveDimension implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(dimensionType, coordinateSet, layer, unit, lineWidth, precision, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.create.html)|创建尺寸标注|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.delete.html)|**_(BETA)_** 删除尺寸标注|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.get.html)|**_(BETA)_** 获取尺寸标注|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.get_1.html)|**_(BETA)_** 获取尺寸标注|
|[getAll(layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.getall.html)|**_(BETA)_** 获取所有尺寸标注|
|[getAllPrimitiveId(layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.getallprimitiveid.html)|**_(BETA)_** 获取所有尺寸标注的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivedimension.modify.html)|**_(BETA)_** 修改尺寸标注|
