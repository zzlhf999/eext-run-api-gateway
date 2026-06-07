---
created: 2026-06-07T15:33:05 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.html
author: 
---

# IPCB_PrimitiveArc class

> ## Excerpt
> Home > IPCB_PrimitiveArc

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveArc](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.html)

圆弧线图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitiveArc implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.html#%E5%A4%87%E6%B3%A8)

直线和圆弧线均为导线，对应画布的线条走线和圆弧走线

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getAdjacentPrimitives()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getadjacentprimitives.html)|**_(BETA)_** 获取相邻的图元对象|
|[getEntireTrack(includeVias)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getentiretrack.html)|**_(BETA)_** 获取整段导线|
|[getEntireTrack(includeVias)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getentiretrack_1.html)|**_(BETA)_** 获取整段导线|
|[getState\_ArcAngle()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_arcangle.html)|获取属性状态：圆弧角度|
|[getState\_EndX()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_endx.html)|获取属性状态：终止位置 X|
|[getState\_EndY()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_endy.html)|获取属性状态：终止位置 Y|
|[getState\_InteractiveMode()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_interactivemode.html)|获取属性状态：交互模式|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_layer.html)|获取属性状态：层|
|[getState\_LineWidth()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_linewidth.html)|获取属性状态：线宽|
|[getState\_Net()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_net.html)|获取属性状态：网络名称|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_StartX()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_startx.html)|获取属性状态：起始位置 X|
|[getState\_StartY()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.getstate_starty.html)|获取属性状态：起始位置 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_ArcAngle(arcAngle)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.setstate_arcangle.html)|**_(BETA)_** 设置属性状态：圆弧角度|
|[setState\_EndX(endX)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.setstate_endx.html)|**_(BETA)_** 设置属性状态：终止位置 X|
|[setState\_EndY(endY)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.setstate_endy.html)|**_(BETA)_** 设置属性状态：终止位置 Y|
|[setState\_InteractiveMode(interactiveMode)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.setstate_interactivemode.html)|**_(BETA)_** 设置属性状态：交互模式|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_LineWidth(lineWidth)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.setstate_linewidth.html)|**_(BETA)_** 设置属性状态：线宽|
|[setState\_Net(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.setstate_net.html)|**_(BETA)_** 设置属性状态：网络名称|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[setState\_StartX(startX)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.setstate_startx.html)|**_(BETA)_** 设置属性状态：起始位置 X|
|[setState\_StartY(startY)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.setstate_starty.html)|**_(BETA)_** 设置属性状态：起始位置 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivearc.tosync.html)|将图元转换为同步图元|
