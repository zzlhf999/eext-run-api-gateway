---
created: 2026-06-07T18:03:12 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivespecialpadshape.html
author: 
---

# TPCB_PrimitiveSpecialPadShape type

> ## Excerpt
> Home > TPCB_PrimitiveSpecialPadShape

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [TPCB\_PrimitiveSpecialPadShape](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivespecialpadshape.html)

特殊焊盘外形

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivespecialpadshape.html#%E7%AD%BE%E5%90%8D)

typescript

```
type TPCB_PrimitiveSpecialPadShape = Array<[number, number, TPCB_PrimitivePadShape]>;
```

## 引用 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivespecialpadshape.html#%E5%BC%95%E7%94%A8)

[TPCB\_PrimitivePadShape](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadshape.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivespecialpadshape.html#%E5%A4%87%E6%B3%A8)

`Array<[startLayer, endLayer, TPCB_PrimitivePadShape]>`

-   `{number}` `startLayer` - 起始层
    
-   `{number}` `endLayer` - 结束层
