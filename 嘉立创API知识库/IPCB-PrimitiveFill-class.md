---
created: 2026-06-07T17:57:38 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.html
author: 
---

# IPCB_PrimitiveFill class

> ## Excerpt
> Home > IPCB_PrimitiveFill

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveFill](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.html)

填充图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitiveFill implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[convertToPolyline()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.converttopolyline.html)|**_(BETA)_** 转换到：折线图元|
|[convertToPour()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.converttopour.html)|**_(BETA)_** 转换到：覆铜边框图元|
|[convertToRegion()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.converttoregion.html)|**_(BETA)_** 转换到：区域图元(默认是禁止区域)|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_ComplexPolygon()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.getstate_complexpolygon.html)|获取属性状态：复杂多边形|
|[getState\_FillMode()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.getstate_fillmode.html)|获取属性状态：填充模式|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.getstate_layer.html)|获取属性状态：层|
|[getState\_LineWidth()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.getstate_linewidth.html)|获取属性状态：线宽|
|[getState\_Net()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.getstate_net.html)|获取属性状态：网络名称|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.getstate_primitivetype.html)|获取属性状态：图元类型|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_ComplexPolygon(complexPolygon)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.setstate_complexpolygon.html)|**_(BETA)_** 设置属性状态：复杂多边形|
|[setState\_FillMode(fillMode)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.setstate_fillmode.html)|**_(BETA)_** 设置属性状态：填充模式|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_LineWidth(lineWidth)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.setstate_linewidth.html)|**_(BETA)_** 设置属性状态：线宽|
|[setState\_Net(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.setstate_net.html)|**_(BETA)_** 设置属性状态：网络名称|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivefill.tosync.html)|将图元转换为同步图元|
