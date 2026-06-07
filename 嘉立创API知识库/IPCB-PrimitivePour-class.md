---
created: 2026-06-07T17:58:17 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.html
author: 
---

# IPCB_PrimitivePour class

> ## Excerpt
> Home > IPCB_PrimitivePour

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitivePour](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.html)

覆铜边框图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitivePour implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[convertToFill()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.converttofill.html)|**_(BETA)_** 转换到：填充图元(默认是填充区域)|
|[convertToPolyline()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.converttopolyline.html)|**_(BETA)_** 转换到：折线图元(默认是线条)|
|[convertToRegion()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.converttoregion.html)|**_(BETA)_** 转换到：区域图元(默认是禁止区域)|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_ComplexPolygon()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_complexpolygon.html)|获取属性状态：复杂多边形|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_layer.html)|获取属性状态：层|
|[getState\_LineWidth()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_linewidth.html)|获取属性状态：线宽|
|[getState\_Net()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_net.html)|获取属性状态：网络名称|
|[getState\_PourFillMethod()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_pourfillmethod.html)|获取属性状态：覆铜填充方法|
|[getState\_PourName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_pourname.html)|获取属性状态：覆铜边框名称|
|[getState\_PourPriority()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_pourpriority.html)|获取属性状态：覆铜优先级|
|[getState\_PreserveSilos()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_preservesilos.html)|获取属性状态：是否保留孤岛|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.getstate_primitivetype.html)|获取属性状态：图元类型|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_ComplexPolygon(complexPolygon)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.setstate_complexpolygon.html)|**_(BETA)_** 设置属性状态：复杂多边形|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_LineWidth(lineWidth)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.setstate_linewidth.html)|**_(BETA)_** 设置属性状态：线宽|
|[setState\_Net(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.setstate_net.html)|**_(BETA)_** 设置属性状态：网络名称|
|[setState\_PourFillMethod(pourFillMethod)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.setstate_pourfillmethod.html)|**_(BETA)_** 设置属性状态：覆铜填充方法|
|[setState\_PourName(pourName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.setstate_pourname.html)|**_(BETA)_** 设置属性状态：覆铜边框名称|
|[setState\_PourPriority(pourPriority)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.setstate_pourpriority.html)|**_(BETA)_** 设置属性状态：覆铜优先级|
|[setState\_PreserveSilos(preserveSilos)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.setstate_preservesilos.html)|**_(BETA)_** 设置属性状态：是否保留孤岛|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepour.tosync.html)|将图元转换为同步图元|
