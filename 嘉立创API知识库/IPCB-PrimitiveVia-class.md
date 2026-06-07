---
created: 2026-06-07T17:58:37 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.html
author: 
---

# IPCB_PrimitiveVia class

> ## Excerpt
> Home > IPCB_PrimitiveVia

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveVia](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.html)

过孔图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitiveVia implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getAdjacentPrimitives()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getadjacentprimitives.html)|**_(BETA)_** 获取相邻的图元对象|
|[getState\_DesignRuleBlindViaName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_designruleblindvianame.html)|获取属性状态：盲埋孔设计规则项名称|
|[getState\_Diameter()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_diameter.html)|获取属性状态：外径|
|[getState\_HoleDiameter()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_holediameter.html)|获取属性状态：孔径|
|[getState\_Net()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_net.html)|获取属性状态：网络名称|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_SolderMaskExpansion()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_soldermaskexpansion.html)|获取属性状态：阻焊/助焊扩展|
|[getState\_ViaType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_viatype.html)|获取属性状态：过孔类型|
|[getState\_X()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_x.html)|获取属性状态：坐标 X|
|[getState\_Y()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.getstate_y.html)|获取属性状态：坐标 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_DesignRuleBlindViaName(designRuleBlindViaName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.setstate_designruleblindvianame.html)|**_(BETA)_** 设置属性状态：盲埋孔设计规则项名称|
|[setState\_Diameter(diameter)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.setstate_diameter.html)|**_(BETA)_** 设置属性状态：外径|
|[setState\_HoleDiameter(holeDiameter)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.setstate_holediameter.html)|**_(BETA)_** 设置属性状态：孔径|
|[setState\_Net(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.setstate_net.html)|**_(BETA)_** 设置属性状态：网络名称|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[setState\_SolderMaskExpansion(solderMaskExpansion)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.setstate_soldermaskexpansion.html)|**_(BETA)_** 设置属性状态：阻焊/助焊扩展|
|[setState\_ViaType(viaType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.setstate_viatype.html)|**_(BETA)_** 设置属性状态：过孔类型|
|[setState\_X(x)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.setstate_x.html)|**_(BETA)_** 设置属性状态：坐标 X|
|[setState\_Y(y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.setstate_y.html)|**_(BETA)_** 设置属性状态：坐标 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivevia.tosync.html)|将图元转换为同步图元|
