---
created: 2026-06-07T17:58:27 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.html
author: 
---

# IPCB_PrimitiveRegion class

> ## Excerpt
> Home > IPCB_PrimitiveRegion

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveRegion](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.html)

区域图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitiveRegion implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[convertToFill()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.converttofill.html)|**_(BETA)_** 转换到：填充图元|
|[convertToPolyline()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.converttopolyline.html)|**_(BETA)_** 转换到：折线图元|
|[convertToPour()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.converttopour.html)|**_(BETA)_** 转换到：覆铜边框图元|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_ComplexPolygon()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.getstate_complexpolygon.html)|获取属性状态：复杂多边形|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.getstate_layer.html)|获取属性状态：层|
|[getState\_LineWidth()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.getstate_linewidth.html)|获取属性状态：线宽|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_RegionName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.getstate_regionname.html)|获取属性状态：区域名称|
|[getState\_RuleType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.getstate_ruletype.html)|获取属性状态：区域规则类型|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_ComplexPolygon(complexPolygon)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.setstate_complexpolygon.html)|**_(BETA)_** 设置属性状态：复杂多边形|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_LineWidth(lineWidth)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.setstate_linewidth.html)|**_(BETA)_** 设置属性状态：线宽|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[setState\_RegionName(regionName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.setstate_regionname.html)|**_(BETA)_** 设置属性状态：区域名称|
|[setState\_RuleType(ruleType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.setstate_ruletype.html)|**_(BETA)_** 设置属性状态：区域规则类型|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitiveregion.tosync.html)|将图元转换为同步图元|
