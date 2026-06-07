---
created: 2026-06-07T15:32:45 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.html
author: 
---

# PCB_PrimitiveRegion class

> ## Excerpt
> Home > PCB_PrimitiveRegion

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitiveRegion](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.html)

PCB & 封装 / 禁止区域和约束区域图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitiveRegion implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(layer, complexPolygon, ruleType, regionName, lineWidth, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.create.html)|**_(BETA)_** 创建区域|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.delete.html)|**_(BETA)_** 删除区域|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.get.html)|**_(BETA)_** 获取区域|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.get_1.html)|**_(BETA)_** 获取区域|
|[getAll(layer, ruleType, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.getall.html)|**_(BETA)_** 获取所有区域|
|[getAllPrimitiveId(layer, ruleType, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.getallprimitiveid.html)|**_(BETA)_** 获取所有区域的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveregion.modify.html)|**_(BETA)_** 修改区域|
