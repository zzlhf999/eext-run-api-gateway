---
created: 2026-06-07T15:32:21 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.html
author: 
---

# PCB_PrimitiveObject class

> ## Excerpt
> Home > PCB_PrimitiveObject

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_PrimitiveObject](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.html)

PCB & 封装 / 二进制内嵌对象图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_PrimitiveObject implements IPCB_PrimitiveAPI
```

**实现自：**[IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.html#%E5%A4%87%E6%B3%A8)

彩色丝印图像属于二进制内嵌对象，需要使用二进制内嵌对象的方法创建和修改

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(layer, topLeftX, topLeftY, binaryData, width, height, rotation, mirror, fileName, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.create.html)|**_(BETA)_** 创建二进制内嵌对象|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.delete.html)|**_(BETA)_** 删除二进制内嵌对象|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.get.html)|**_(BETA)_** 获取二进制内嵌对象|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.get_1.html)|**_(BETA)_** 获取二进制内嵌对象|
|[getAll(layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.getall.html)|**_(BETA)_** 获取所有二进制内嵌对象|
|[getAllPrimitiveId(layer, primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.getallprimitiveid.html)|**_(BETA)_** 获取所有二进制内嵌对象的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitiveobject.modify.html)|**_(BETA)_** 修改二进制内嵌对象|
