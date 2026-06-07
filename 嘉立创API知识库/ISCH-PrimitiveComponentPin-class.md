---
created: 2026-06-07T15:25:23 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.html
author: 
---

# ISCH_PrimitiveComponentPin class

> ## Excerpt
> Home > ISCH_PrimitiveComponentPin

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISCH\_PrimitiveComponentPin](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.html)

器件引脚图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class ISCH_PrimitiveComponentPin extends ISCH_PrimitivePin
```

**扩展自：**[ISCH\_PrimitivePin](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.html#%E5%A4%87%E6%B3%A8)

器件引脚图元是一个特殊的图元，它指的是在原理图画布上关联到符号的引脚

器件引脚图元仅可更改 `pinNumber`、`noConnected` 属性，其它所有属性均为只读， 并且你只能通过 [器件类的 getAllPinsByPrimitiveId 方法](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.getallpinsbyprimitiveid.html) 或 获取到器件引脚图元

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[primitiveType](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.primitivetype.html)|`protected`
`readonly`|[ESCH\_PrimitiveType.COMPONENT\_PIN](https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_primitivetype.html)|图元类型|

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[getState\_NoConnected()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.getstate_noconnected.html)|获取属性状态：是否存在非连接标识|
|[setState\_NoConnected(noConnected)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.setstate_noconnected.html)|设置属性状态：是否存在非连接标识|
