---
created: 2026-06-07T15:31:10 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.html
author: 
---

# ISCH_PrimitiveAPI interface

> ## Excerpt
> Home > ISCH_PrimitiveAPI

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISCH\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.html)

原理图图元接口

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ISCH_PrimitiveAPI
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[create](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.create.html)|(...args: any\[\]) => [ISCH\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitive.html)|
|[delete](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.delete.html)|(primitiveIds: string|
|[get](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.get.html)|{ (primitiveIds: string): [ISCH\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitive.html)|
|[getAll](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.getall.html)|(...args: any\[\]) => Array<[ISCH\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitive.html)\>|
|[getAllPrimitiveId](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.getallprimitiveid.html)|(...args: any\[\]) => Array<string>|
|[modify](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.modify.html)|(primitiveId: string|
