---
created: 2026-06-07T18:01:34 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_complexpolygon.html
author: 
---

# IPCB_ComplexPolygon class

> ## Excerpt
> Home > IPCB_ComplexPolygon

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_ComplexPolygon](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_complexpolygon.html)

复杂多边形

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_complexpolygon.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_ComplexPolygon
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_complexpolygon.html#%E5%A4%87%E6%B3%A8)

复杂多边形可以包含多个单多边形，通过 [fill-rule](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Attribute/fill-rule) 将其组合，以实现多边形的布尔运算。 目前嘉立创 EDA 专业版固定使用 [nonzero](https://developer.mozilla.org/zh-CN/docs/Web/SVG/Attribute/fill-rule#nonzero) 这个 fill-rule。

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_complexpolygon.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[addSource(complexPolygon)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_complexpolygon.addsource.html)|添加多边形数据|
|[getSource()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_complexpolygon.getsource.html)|获取多边形数据|
|[getSourceStrictComplex()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_complexpolygon.getsourcestrictcomplex.html)|获取复杂多边形数据|
|[toPolygon()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_complexpolygon.topolygon.html)|拆分为单多边形数组|
