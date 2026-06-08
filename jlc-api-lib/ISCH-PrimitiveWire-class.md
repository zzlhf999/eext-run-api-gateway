---
created: 2026-06-07T15:26:01 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.html
author: 
---

# ISCH_PrimitiveWire class

> ## Excerpt
> Home > ISCH_PrimitiveWire

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISCH\_PrimitiveWire](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.html)

导线图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class ISCH_PrimitiveWire implements ISCH_Primitive
```

**实现自：**[ISCH\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.html#%E5%A4%87%E6%B3%A8)

尚未解决的问题：

`ISCH_PrimitiveWire.net` 全局网络名属性因其涉及多图页刷新，当前获取的值可能为 \*\*错误\*\* 的。 当你尝试为一个导线、总线设置多个名称（放置多个网络标签）时，获取到的 `net` 属性可能并不是当前最新的， 需要等待画布事件异步刷新全局网络后，再行获取。

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_Color()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.getstate_color.html)|获取属性状态：总线颜色|
|[getState\_Line()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.getstate_line.html)|获取属性状态：多段线坐标组|
|[getState\_LineType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.getstate_linetype.html)|获取属性状态：线型|
|[getState\_LineWidth()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.getstate_linewidth.html)|获取属性状态：线宽|
|[getState\_Net()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.getstate_net.html)|获取属性状态：网络名称|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.getstate_primitivetype.html)|获取属性状态：图元类型|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.isasync.html)|查询图元是否为异步图元|
|[setState\_Color(color)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.setstate_color.html)|**_(BETA)_** 设置属性状态：导线颜色|
|[setState\_Line(line)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.setstate_line.html)|**_(BETA)_** 设置属性状态：多段线坐标组|
|[setState\_LineType(lineType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.setstate_linetype.html)|**_(BETA)_** 设置属性状态：线型|
|[setState\_LineWidth(lineWidth)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.setstate_linewidth.html)|**_(BETA)_** 设置属性状态：线宽|
|[setState\_Net(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.setstate_net.html)|**_(BETA)_** 设置属性状态：网络名称|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivewire.tosync.html)|将图元转换为同步图元|
