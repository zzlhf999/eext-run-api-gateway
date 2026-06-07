---
created: 2026-06-07T17:58:12 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.html
author: 
---

# IPCB_PrimitivePolyline class

> ## Excerpt
> Home > IPCB_PrimitivePolyline

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitivePolyline](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.html)

折线图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitivePolyline implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[convertToFill()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.converttofill.html)|**_(BETA)_** 转换到：填充图元|
|[convertToPour()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.converttopour.html)|**_(BETA)_** 转换到：覆铜边框图元|
|[convertToRegion()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.converttoregion.html)|**_(BETA)_** 转换到：区域图元|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.getstate_layer.html)|获取属性状态：层|
|[getState\_LineWidth()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.getstate_linewidth.html)|获取属性状态：线宽|
|[getState\_Net()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.getstate_net.html)|获取属性状态：网络名称|
|[getState\_Polygon()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.getstate_polygon.html)|获取属性状态：单多边形|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.getstate_primitivetype.html)|获取属性状态：图元类型|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_LineWidth(lineWidth)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.setstate_linewidth.html)|**_(BETA)_** 设置属性状态：线宽|
|[setState\_Net(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.setstate_net.html)|**_(BETA)_** 设置属性状态：网络名称|
|[setState\_Polygon(polygon)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.setstate_polygon.html)|**_(BETA)_** 设置属性状态：单多边形|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepolyline.tosync.html)|将图元转换为同步图元|
