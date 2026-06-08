---
created: 2026-06-07T18:02:07 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html
author: 
---

# IPCB_PrimitiveAPI interface

> ## Excerpt
> Home > IPCB_PrimitiveAPI

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html)

PCB 图元接口

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface IPCB_PrimitiveAPI
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[create](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.create.html)|(...args: any\[\]) => [IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)|
|[delete](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.delete.html)|(primitiveIds: string|
|[get](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.get.html)|{ (primitiveIds: string): [IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)|
|[getAll](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.getall.html)|(...args: any\[\]) => Array<[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)\>|
|[getAllPrimitiveId](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.getallprimitiveid.html)|(...args: any\[\]) => Array<string>|
|[modify](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveapi.modify.html)|(primitiveId: string|
