---
created: 2026-06-07T17:57:54 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.html
author: 
---

# IPCB_PrimitiveObject class

> ## Excerpt
> Home > IPCB_PrimitiveObject

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveObject](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.html)

二进制内嵌对象图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitiveObject implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_BinaryData()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_binarydata.html)|获取属性状态：二进制数据|
|[getState\_FileName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_filename.html)|获取属性状态：文件名|
|[getState\_Height()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_height.html)|获取属性状态：高|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_layer.html)|获取属性状态：层|
|[getState\_Mirror()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_mirror.html)|获取属性状态：是否水平镜像|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_Rotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_rotation.html)|获取属性状态：旋转角度|
|[getState\_TopLeftX()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_topleftx.html)|获取属性状态：左上点 X|
|[getState\_TopLeftY()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_toplefty.html)|获取属性状态：左上点 Y|
|[getState\_Width()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.getstate_width.html)|获取属性状态：宽|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_BinaryData(binaryData)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.setstate_binarydata.html)|设置属性状态：二进制数据|
|[setState\_FileName(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.setstate_filename.html)|设置属性状态：文件名|
|[setState\_Height(height)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.setstate_height.html)|设置属性状态：高|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_Mirror(mirror)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.setstate_mirror.html)|设置属性状态：是否水平镜像|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[setState\_Rotation(rotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.setstate_rotation.html)|设置属性状态：旋转角度|
|[setState\_TopLeftX(topLeftX)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.setstate_topleftx.html)|设置属性状态：左上点 X|
|[setState\_TopLeftY(topLeftY)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.setstate_toplefty.html)|设置属性状态：左上点 Y|
|[setState\_Width(width)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.setstate_width.html)|设置属性状态：宽|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveobject.tosync.html)|将图元转换为同步图元|
