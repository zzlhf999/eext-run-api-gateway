---
created: 2026-06-07T17:58:32 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.html
author: 
---

# IPCB_PrimitiveString class

> ## Excerpt
> Home > IPCB_PrimitiveString

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveString](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.html)

文本图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitiveString implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## Constructors [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.html#constructors)

|Constructor|修饰符|描述|
|---|---|---|
|[(constructor)(layer, x, y, text, fontFamily, fontSize, lineWidth, alignMode, rotation, reverse, expansion, mirror, primitiveLock, primitiveId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring._constructor_.html)|Constructs a new instance of the `IPCB_PrimitiveString` class|

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[getState\_AlignMode()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_alignmode.html)|获取属性状态：对齐模式|
|[getState\_Expansion()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_expansion.html)|获取属性状态：反相扩展|
|[getState\_FontFamily()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_fontfamily.html)|获取属性状态：字体|
|[getState\_FontSize()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_fontsize.html)|获取属性状态：字号|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_layer.html)|获取属性状态：层|
|[getState\_LineWidth()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_linewidth.html)|获取属性状态：线宽|
|[getState\_Mirror()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_mirror.html)|获取属性状态：是否镜像|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_Reverse()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_reverse.html)|获取属性状态：是否反相|
|[getState\_Rotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_rotation.html)|获取属性状态：旋转角度|
|[getState\_Text()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_text.html)|获取属性状态：文本内容|
|[getState\_X()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_x.html)|获取属性状态：坐标 X|
|[getState\_Y()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.getstate_y.html)|获取属性状态：坐标 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.isasync.html)|查询图元是否为异步图元|
|[setState\_AlignMode(alignMode)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_alignmode.html)|**_(BETA)_** 设置属性状态：对齐模式|
|[setState\_Expansion(expansion)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_expansion.html)|**_(BETA)_** 设置属性状态：反相扩展|
|[setState\_FontFamily(fontFamily)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_fontfamily.html)|**_(BETA)_** 设置属性状态：字体|
|[setState\_FontSize(fontSize)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_fontsize.html)|**_(BETA)_** 设置属性状态：字号|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_LineWidth(lineWidth)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_linewidth.html)|**_(BETA)_** 设置属性状态：线宽|
|[setState\_Mirror(mirror)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_mirror.html)|**_(BETA)_** 设置属性状态：是否镜像|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[setState\_Reverse(reverse)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_reverse.html)|**_(BETA)_** 设置属性状态：是否反相|
|[setState\_Rotation(rotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_rotation.html)|**_(BETA)_** 设置属性状态：旋转角度|
|[setState\_Text(text)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_text.html)|**_(BETA)_** 设置属性状态：文本内容|
|[setState\_X(x)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_x.html)|**_(BETA)_** 设置属性状态：坐标 X|
|[setState\_Y(y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.setstate_y.html)|**_(BETA)_** 设置属性状态：坐标 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivestring.tosync.html)|将图元转换为同步图元|
