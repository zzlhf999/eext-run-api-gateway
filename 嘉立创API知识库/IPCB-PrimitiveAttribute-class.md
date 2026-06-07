---
created: 2026-06-07T15:33:09 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.html
author: 
---

# IPCB_PrimitiveAttribute class

> ## Excerpt
> Home > IPCB_PrimitiveAttribute

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveAttribute](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.html)

属性图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitiveAttribute implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## Constructors [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.html#constructors)

|Constructor|修饰符|描述|
|---|---|---|
|[(constructor)(layer, x, y, key, value, keyVisible, valueVisible, fontFamily, fontSize, lineWidth, alignMode, rotation, reverse, expansion, mirror, primitiveLock, primitiveId, parentPrimitiveId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute._constructor_.html)|Constructs a new instance of the `IPCB_PrimitiveAttribute` class|

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[getState\_AlignMode()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_alignmode.html)|获取属性状态：对齐模式|
|[getState\_Expansion()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_expansion.html)|获取属性状态：反相扩展|
|[getState\_FontFamily()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_fontfamily.html)|获取属性状态：字体|
|[getState\_FontSize()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_fontsize.html)|获取属性状态：字号|
|[getState\_Key()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_key.html)|获取属性状态：Key|
|[getState\_KeyVisible()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_keyvisible.html)|获取属性状态：Key 是否可见|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_layer.html)|获取属性状态：层|
|[getState\_LineWidth()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_linewidth.html)|获取属性状态：线宽|
|[getState\_Mirror()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_mirror.html)|获取属性状态：是否镜像|
|[getState\_ParentPrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_parentprimitiveid.html)|获取属性状态：关联的父图元 ID|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_Reverse()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_reverse.html)|获取属性状态：是否反相|
|[getState\_Rotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_rotation.html)|获取属性状态：旋转角度|
|[getState\_Value()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_value.html)|获取属性状态：Value|
|[getState\_ValueVisible()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_valuevisible.html)|获取属性状态：Value 是否可见|
|[getState\_X()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_x.html)|获取属性状态：坐标 X|
|[getState\_Y()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.getstate_y.html)|获取属性状态：坐标 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.isasync.html)|查询图元是否为异步图元|
|[setState\_AlignMode(alignMode)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_alignmode.html)|**_(BETA)_** 设置属性状态：对齐模式|
|[setState\_Expansion(expansion)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_expansion.html)|**_(BETA)_** 设置属性状态：反相扩展|
|[setState\_FontFamily(fontFamily)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_fontfamily.html)|**_(BETA)_** 设置属性状态：字体|
|[setState\_FontSize(fontSize)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_fontsize.html)|**_(BETA)_** 设置属性状态：字号|
|[setState\_Key(key)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_key.html)|**_(BETA)_** 设置属性状态：Key|
|[setState\_KeyVisible(keyVisible)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_keyvisible.html)|**_(BETA)_** 设置属性状态：Key 是否可见|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_LineWidth(lineWidth)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_linewidth.html)|**_(BETA)_** 设置属性状态：线宽|
|[setState\_Mirror(mirror)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_mirror.html)|**_(BETA)_** 设置属性状态：是否镜像|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[setState\_Reverse(reverse)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_reverse.html)|**_(BETA)_** 设置属性状态：是否反相|
|[setState\_Rotation(rotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_rotation.html)|**_(BETA)_** 设置属性状态：旋转角度|
|[setState\_Value(value)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_value.html)|**_(BETA)_** 设置属性状态：Value|
|[setState\_ValueVisible(valueVisible)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_valuevisible.html)|**_(BETA)_** 设置属性状态：Value 是否可见|
|[setState\_X(x)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_x.html)|**_(BETA)_** 设置属性状态：坐标 X|
|[setState\_Y(y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.setstate_y.html)|**_(BETA)_** 设置属性状态：坐标 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveattribute.tosync.html)|将图元转换为同步图元|
