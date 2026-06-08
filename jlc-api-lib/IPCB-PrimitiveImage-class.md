---
created: 2026-06-07T17:57:44 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.html
author: 
---

# IPCB_PrimitiveImage class

> ## Excerpt
> Home > IPCB_PrimitiveImage

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveImage](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.html)

图像图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitiveImage implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_ComplexPolygon()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_complexpolygon.html)|获取属性状态：图像源数据（复杂多边形）|
|[getState\_Height()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_height.html)|获取属性状态：高|
|[getState\_HorizonMirror()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_horizonmirror.html)|获取属性状态：是否水平镜像|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_layer.html)|获取属性状态：层|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_Rotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_rotation.html)|获取属性状态：旋转角度|
|[getState\_Width()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_width.html)|获取属性状态：宽|
|[getState\_X()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_x.html)|获取属性状态：BBox 左上点坐标 X|
|[getState\_Y()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.getstate_y.html)|获取属性状态：BBox 左上点坐标 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_Height(height)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.setstate_height.html)|**_(BETA)_** 设置属性状态：高|
|[setState\_HorizonMirror(horizonMirror)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.setstate_horizonmirror.html)|**_(BETA)_** 设置属性状态：是否水平镜像|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[setState\_Rotation(rotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.setstate_rotation.html)|**_(BETA)_** 设置属性状态：旋转角度|
|[setState\_Width(width)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.setstate_width.html)|**_(BETA)_** 设置属性状态：宽|
|[setState\_X(x)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.setstate_x.html)|**_(BETA)_** 设置属性状态：BBox 左上点坐标 X|
|[setState\_Y(y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.setstate_y.html)|**_(BETA)_** 设置属性状态：BBox 左上点坐标 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveimage.tosync.html)|将图元转换为同步图元|
