---
created: 2026-06-07T15:24:09 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.html
author: 
---

# SCH_PrimitivePin class

> ## Excerpt
> Home > SCH_PrimitivePin

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SCH\_PrimitivePin](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.html)

原理图 & 符号 / 引脚图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SCH_PrimitivePin implements ISCH_PrimitiveAPI
```

**实现自：**[ISCH\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.html#%E5%A4%87%E6%B3%A8)

引脚图元仅符号编辑器可用，在原理图图页内，关联到符号的引脚被称为 [器件引脚图元](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(x, y, pinNumber, pinName, rotation, pinLength, pinColor, pinShape, pinType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.create.html)|**_(BETA)_** 创建引脚|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.delete.html)|**_(BETA)_** 删除引脚|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.get.html)|**_(BETA)_** 获取引脚|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.get_1.html)|**_(BETA)_** 获取引脚|
|[getAll()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.getall.html)|**_(BETA)_** 获取所有引脚|
|[getAllPrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.getallprimitiveid.html)|**_(BETA)_** 获取所有引脚的图元 ID|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivepin.modify.html)|**_(BETA)_** 修改引脚|
