---
created: 2026-06-07T17:58:07 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.html
author: 
---

# IPCB_PrimitiveComponentPad class

> ## Excerpt
> Home > IPCB_PrimitiveComponentPad

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveComponentPad](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.html)

器件焊盘图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitiveComponentPad extends IPCB_PrimitivePad
```

**扩展自：**[IPCB\_PrimitivePad](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.html#%E5%A4%87%E6%B3%A8)

器件焊盘图元是一个特殊的图元，它指的是在 PCB 画布上关联到封装的焊盘

你只能通过 [器件类的 getAllPinsByPrimitiveId 方法](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_primitivecomponent.getallpinsbyprimitiveid.html) 或 [器件图元的 getAllPads 方法](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getallpins.html) 获取到器件焊盘图元

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[primitiveType](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.primitivetype.html)|`protected`
`readonly`|[EPCB\_PrimitiveType.COMPONENT\_PAD](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivetype.html)|图元类型|

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getConnectedPrimitives(onlyCentreConnection)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.getconnectedprimitives.html)|**_(BETA)_** 获取连接的图元|
|[getConnectedPrimitives(onlyCentreConnection)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.getconnectedprimitives_1.html)|
|[getState\_ParentComponentPrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.getstate_parentcomponentprimitiveid.html)|获取属性状态：父器件图元 ID|
|[setState\_ParentComponentPrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponentpad.setstate_parentcomponentprimitiveid.html)|设置属性状态：父器件图元 ID|
