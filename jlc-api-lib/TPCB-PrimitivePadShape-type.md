---
created: 2026-06-07T18:03:08 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadshape.html
author: 
---

# TPCB_PrimitivePadShape type

> ## Excerpt
> Home > TPCB_PrimitivePadShape

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [TPCB\_PrimitivePadShape](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadshape.html)

焊盘外形

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadshape.html#%E7%AD%BE%E5%90%8D)

typescript

```
type TPCB_PrimitivePadShape = [EPCB_PrimitivePadShapeType.ELLIPSE | EPCB_PrimitivePadShapeType.OBLONG | EPCB_PrimitivePadShapeType.REGULAR_POLYGON, number, number] | [EPCB_PrimitivePadShapeType.RECTANGLE, number, number, number] | [EPCB_PrimitivePadShapeType.POLYLINE_COMPLEX_POLYGON, TPCB_PolygonSourceArray | Array<TPCB_PolygonSourceArray>];
```

## 引用 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadshape.html#%E5%BC%95%E7%94%A8)

[EPCB\_PrimitivePadShapeType.ELLIPSE](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivepadshapetype.html), [EPCB\_PrimitivePadShapeType.OBLONG](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivepadshapetype.html), [EPCB\_PrimitivePadShapeType.REGULAR\_POLYGON](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivepadshapetype.html), [EPCB\_PrimitivePadShapeType.RECTANGLE](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivepadshapetype.html), [EPCB\_PrimitivePadShapeType.POLYLINE\_COMPLEX\_POLYGON](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivepadshapetype.html), [TPCB\_PolygonSourceArray](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_polygonsourcearray.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_primitivepadshape.html#%E5%A4%87%E6%B3%A8)

焊盘当前存在以下四种 [外形种类](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_primitivepadshapetype.html)：

① 圆形

`[EPCB_PrimitivePadShapeType.ELLIPSE, width, height]`

-   `{number}` `width` - 宽
    
-   `{number}` `height` - 高
    

② 矩形

`[EPCB_PrimitivePadShapeType.RECTANGLE, width, height, round]`

-   `{number}` `width` - 宽
    
-   `{number}` `height` - 高
    
-   `{number}` `round` - 圆角半径
    

③ 正多边形

`[EPCB_PrimitivePadShapeType.REGULAR_POLYGON, diameter, numberOfSides]`

-   `{number}` `diameter` - 直径
    
-   `{number}` `numberOfSides` - 边数（＞ 2）
    

④ 折线复杂多边形

`[EPCB_PrimitivePadShapeType.POLYLINE_COMPLEX_POLYGON, complexPolygon]`

-   `{TPCB_PolygonSourceArray | Array<TPCB_PolygonSourceArray>}` `complexPolygon` - 复杂多边形源数组，可以使用 [IPCB\_ComplexPolygon.getSource()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_complexpolygon.getsource.html) 获取
