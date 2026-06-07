---
created: 2026-06-07T15:25:17 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.html
author: 
---

# ISCH_PrimitivePin class

> ## Excerpt
> Home > ISCH_PrimitivePin

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISCH\_PrimitivePin](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.html)

引脚图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class ISCH_PrimitivePin implements ISCH_Primitive
```

**实现自：**[ISCH\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.html#%E5%A4%87%E6%B3%A8)

引脚图元仅符号编辑器可用，在原理图图页内，关联到符号的引脚被称为 [器件引脚图元](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponentpin.html)

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[async](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.async.html)|`protected`|boolean|异步|
|[pinColor](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.pincolor.html)|`protected`|string|null|
|[pinLength](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.pinlength.html)|`protected`|number|引脚长度|
|[pinName](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.pinname.html)|`protected`|string|引脚名称|
|[pinNumber](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.pinnumber.html)|`protected`|string|引脚编号|
|[pinShape](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.pinshape.html)|`protected`|[ESCH\_PrimitivePinShape](https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_primitivepinshape.html)|引脚形状|
|[pinType](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.pintype.html)|`protected`|[ESCH\_PrimitivePinType](https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_primitivepintype.html)|引脚类型|
|[primitiveId?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.primitiveid.html)|`protected`|string|_（可选）_ 图元 ID|
|[primitiveType](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.primitivetype.html)|`protected`
`readonly`|[ESCH\_PrimitiveType](https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_primitivetype.html)|图元类型|
|[rotation](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.rotation.html)|`protected`|number|旋转角度|
|[x](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.x.html)|`protected`|number|坐标 X|
|[y](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.y.html)|`protected`|number|坐标 Y|

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_OtherProperty()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_otherproperty.html)|获取属性状态：其它参数|
|[getState\_PinColor()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_pincolor.html)|获取属性状态：引脚颜色|
|[getState\_PinLength()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_pinlength.html)|获取属性状态：引脚长度|
|[getState\_PinName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_pinname.html)|获取属性状态：引脚名称|
|[getState\_PinNumber()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_pinnumber.html)|获取属性状态：引脚编号|
|[getState\_PinShape()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_pinshape.html)|获取属性状态：引脚形状|
|[getState\_pinType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_pintype.html)|获取属性状态：引脚类型|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_Rotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_rotation.html)|获取属性状态：旋转角度|
|[getState\_X()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_x.html)|获取属性状态：坐标 X|
|[getState\_Y()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.getstate_y.html)|获取属性状态：坐标 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_OtherProperty(otherProperty)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.setstate_otherproperty.html)|**_(BETA)_** 设置属性状态：其它参数|
|[setState\_PinColor(pinColor)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.setstate_pincolor.html)|**_(BETA)_** 设置属性状态：引脚颜色|
|[setState\_PinLength(pinLength)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.setstate_pinlength.html)|**_(BETA)_** 设置属性状态：引脚长度|
|[setState\_PinName(pinName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.setstate_pinname.html)|**_(BETA)_** 设置属性状态：引脚名称|
|[setState\_PinNumber(pinNumber)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.setstate_pinnumber.html)|**_(BETA)_** 设置属性状态：引脚编号|
|[setState\_PinShape(pinShape)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.setstate_pinshape.html)|**_(BETA)_** 设置属性状态：引脚形状|
|[setState\_PinType(pinType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.setstate_pintype.html)|**_(BETA)_** 设置属性状态：引脚类型|
|[setState\_Rotation(rotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.setstate_rotation.html)|**_(BETA)_** 设置属性状态：旋转角度|
|[setState\_X(x)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.setstate_x.html)|**_(BETA)_** 设置属性状态：坐标 X|
|[setState\_Y(y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.setstate_y.html)|**_(BETA)_** 设置属性状态：坐标 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivepin.tosync.html)|将图元转换为同步图元|
