---
created: 2026-06-07T17:58:02 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.html
author: 
---

# IPCB_PrimitivePad class

> ## Excerpt
> Home > IPCB_PrimitivePad

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitivePad](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.html)

焊盘图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitivePad implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.html#%E5%A4%87%E6%B3%A8)

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[async](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.async.html)|`protected`|boolean|异步|
|[heatWelding](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.heatwelding.html)|`protected`|IPCB\_PrimitivePadHeatWelding|null|
|[hole](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.hole.html)|`protected`|[TPCB\_PrimitivePadHole](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadhole.html)|null|
|[holeOffsetX](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.holeoffsetx.html)|`protected`|number|孔偏移 X|
|[holeOffsetY](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.holeoffsety.html)|`protected`|number|孔偏移 Y|
|[holeRotation](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.holerotation.html)|`protected`|number|孔相对于焊盘的旋转角度|
|[layer](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.layer.html)|`protected`|[TPCB\_LayersOfPad](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersofpad.html)|层|
|[metallization](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.metallization.html)|`protected`|boolean|是否金属化孔壁|
|[net?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.net.html)|`protected`|string|_（可选）_ 网络名称|
|[pad?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.pad.html)|`protected`|[TPCB\_PrimitivePadShape](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadshape.html)|_（可选）_ 焊盘外形|
|[padNumber](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.padnumber.html)|`protected`|string|焊盘编号|
|[padType](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.padtype.html)|`protected`|[EPCB\_PrimitivePadType](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivepadtype.html)|焊盘类型|
|[primitiveId?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.primitiveid.html)|`protected`|string|_（可选）_ 图元 ID|
|[primitiveLock](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.primitivelock.html)|`protected`|boolean|是否锁定|
|[primitiveType](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.primitivetype.html)|`protected`
`readonly`|[EPCB\_PrimitiveType](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivetype.html)|图元类型|
|[rotation](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.rotation.html)|`protected`|number|旋转角度|
|[solderMaskAndPasteMaskExpansion](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.soldermaskandpastemaskexpansion.html)|`protected`|[IPCB\_PrimitiveSolderMaskAndPasteMaskExpansion](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivesoldermaskandpastemaskexpansion.html)|null|
|[specialPad?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.specialpad.html)|`protected`|[TPCB\_PrimitiveSpecialPadShape](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivespecialpadshape.html)|_（可选）_ 特殊焊盘外形|
|[x](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.x.html)|`protected`|number|位置 X|
|[y](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.y.html)|`protected`|number|位置 Y|

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.create.html)|**_(BETA)_** 在 PCB 画布中创建图元|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_HeatWelding()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_heatwelding.html)|获取属性状态：热焊优化参数|
|[getState\_Hole()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_hole.html)|获取属性状态：孔|
|[getState\_HoleOffsetX()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_holeoffsetx.html)|获取属性状态：孔偏移 X|
|[getState\_HoleOffsetY()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_holeoffsety.html)|获取属性状态：孔偏移 Y|
|[getState\_HoleRotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_holerotation.html)|获取属性状态：孔相对于焊盘的旋转角度|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_layer.html)|获取属性状态：层|
|[getState\_Metallization()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_metallization.html)|获取属性状态：是否金属化孔壁|
|[getState\_Net()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_net.html)|获取属性状态：网络名称|
|[getState\_Pad()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_pad.html)|获取属性状态：焊盘外形|
|[getState\_PadNumber()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_padnumber.html)|获取属性状态：焊盘编号|
|[getState\_PadType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_padtype.html)|获取属性状态：焊盘类型|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_Rotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_rotation.html)|获取属性状态：旋转角度|
|[getState\_SolderMaskAndPasteMaskExpansion()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_soldermaskandpastemaskexpansion.html)|获取属性状态：阻焊/助焊扩展|
|[getState\_SpecialPad()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_specialpad.html)|获取属性状态：特殊焊盘外形|
|[getState\_X()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_x.html)|获取属性状态：位置 X|
|[getState\_Y()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.getstate_y.html)|获取属性状态：位置 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_HeatWelding(heatWelding)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_heatwelding.html)|**_(BETA)_** 设置属性状态：热焊优化参数|
|[setState\_Hole(hole)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_hole.html)|**_(BETA)_** 设置属性状态：孔|
|[setState\_HoleOffsetX(holeOffsetX)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_holeoffsetx.html)|**_(BETA)_** 设置属性状态：孔偏移 X|
|[setState\_HoleOffsetY(holeOffsetY)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_holeoffsety.html)|**_(BETA)_** 设置属性状态：孔偏移 Y|
|[setState\_HoleRotation(holeRotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_holerotation.html)|**_(BETA)_** 设置属性状态：孔相对于焊盘的旋转角度|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_Metallization(metallization)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_metallization.html)|**_(BETA)_** 设置属性状态：是否金属化孔壁|
|[setState\_Net(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_net.html)|**_(BETA)_** 设置属性状态：网络|
|[setState\_Pad(pad)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_pad.html)|**_(BETA)_** 设置属性状态：焊盘外形|
|[setState\_PadNumber(padNumber)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_padnumber.html)|**_(BETA)_** 设置属性状态：焊盘编号|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[setState\_Rotation(rotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_rotation.html)|**_(BETA)_** 设置属性状态：旋转角度|
|[setState\_SolderMaskAndPasteMaskExpansion(solderMaskAndPasteMaskExpansion)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_soldermaskandpastemaskexpansion.html)|**_(BETA)_** 设置属性状态：阻焊/助焊扩展|
|[setState\_SpecialPad(specialPad)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_specialpad.html)|**_(BETA)_** 设置属性状态：特殊焊盘外形|
|[setState\_X(x)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_x.html)|**_(BETA)_** 设置属性状态：位置 X|
|[setState\_Y(y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.setstate_y.html)|**_(BETA)_** 设置属性状态：位置 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivepad.tosync.html)|将图元转换为同步图元|
