---
created: 2026-06-07T15:25:00 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.html
author: 
---

# ISCH_PrimitiveBus class

> ## Excerpt
> Home > ISCH_PrimitiveBus

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISCH\_PrimitiveBus](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.html)

总线图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class ISCH_PrimitiveBus implements ISCH_Primitive
```

**实现自：**[ISCH\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.html#%E5%A4%87%E6%B3%A8)

尚未解决的问题：

`ISCH_PrimitiveWire.net` 全局网络名属性因其涉及多图页刷新，当前获取的值可能为 \*\*错误\*\* 的。 当你尝试为一个导线、总线设置多个名称（放置多个网络标签）时，获取到的 `net` 属性可能并不是当前最新的， 需要等待画布事件异步刷新全局网络后，再行获取。

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_BusName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.getstate_busname.html)|获取属性状态：总线名称|
|[getState\_Color()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.getstate_color.html)|获取属性状态：总线颜色|
|[getState\_Line()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.getstate_line.html)|获取属性状态：多段线坐标组|
|[getState\_LineType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.getstate_linetype.html)|获取属性状态：线型|
|[getState\_LineWidth()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.getstate_linewidth.html)|获取属性状态：线宽|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.getstate_primitivetype.html)|获取属性状态：图元类型|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.isasync.html)|查询图元是否为异步图元|
|[setState\_BusName(busName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.setstate_busname.html)|**_(BETA)_** 设置属性状态：总线名称|
|[setState\_Color(color)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.setstate_color.html)|**_(BETA)_** 设置属性状态：总线颜色|
|[setState\_Line(line)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.setstate_line.html)|**_(BETA)_** 设置属性状态：多段线坐标组|
|[setState\_LineType(lineType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.setstate_linetype.html)|**_(BETA)_** 设置属性状态：线型|
|[setState\_LineWidth(lineWidth)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.setstate_linewidth.html)|**_(BETA)_** 设置属性状态：线宽|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivebus.tosync.html)|将图元转换为同步图元|
