---
created: 2026-06-07T18:03:05 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadhole.html
author: 
---

# TPCB_PrimitivePadHole type

> ## Excerpt
> Home > TPCB_PrimitivePadHole

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [TPCB\_PrimitivePadHole](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadhole.html)

焊盘钻孔

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadhole.html#%E7%AD%BE%E5%90%8D)

typescript

```
type TPCB_PrimitivePadHole = [EPCB_PrimitivePadHoleType.ROUND, number] | [EPCB_PrimitivePadHoleType.SLOT, number, number];
```

## 引用 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadhole.html#%E5%BC%95%E7%94%A8)

[EPCB\_PrimitivePadHoleType.ROUND](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivepadholetype.html), [EPCB\_PrimitivePadHoleType.SLOT](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivepadholetype.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadhole.html#%E5%A4%87%E6%B3%A8)

焊盘钻孔当前存在以下两种 [类型](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivepadholetype.html)：

① 圆形

`[EPCB_PrimitivePadHoleType.ROUND, diameter]`

-   `{number}` `diameter` - 直径

② 插槽

`[EPCB_PrimitivePadHoleType.SLOT, diameter, length]`

-   `{number}` `length` - 长度，长度不能小于直径,长度小于直径的话长度的值跟随直径
    
-   `{number}` `diameter` - 直径
