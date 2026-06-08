---
created: 2026-06-07T18:01:44 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivesoldermaskandpastemaskexpansion.html
author: 
---

# IPCB_PrimitiveSolderMaskAndPasteMas

> ## Excerpt
> Home > IPCB_PrimitiveSolderMaskAndPasteMaskExpansion

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveSolderMaskAndPasteMaskExpansion](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivesoldermaskandpastemaskexpansion.html)

阻焊/助焊扩展

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivesoldermaskandpastemaskexpansion.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface IPCB_PrimitiveSolderMaskAndPasteMaskExpansion
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivesoldermaskandpastemaskexpansion.html#%E5%A4%87%E6%B3%A8)

本参数设置包含以下三类情况：

1.  当图元为顶层/底层贴片焊盘时，允许设置对应层的阻焊/助焊扩展，其余设置不生效
    
2.  当图元为通孔焊盘时，允许设置顶层/底层的阻焊扩展，助焊扩展的设置不生效
    
3.  当图元为过孔时，允许设置顶层/底层的阻焊扩展，助焊扩展的设置不生效，如若为盲孔，则视其暴露层生效其阻焊扩展设置
    

助焊扩展在一般情况下仅用于钢网生产等特定用途，不了解其作用请安心地忽略其参数设置

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivesoldermaskandpastemaskexpansion.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[bottomPasteMask?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivesoldermaskandpastemaskexpansion.bottompastemask.html)|number|_（可选）_ 底层助焊扩展|
|[bottomSolderMask?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivesoldermaskandpastemaskexpansion.bottomsoldermask.html)|number|_（可选）_ 底层阻焊扩展|
|[topPasteMask?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivesoldermaskandpastemaskexpansion.toppastemask.html)|number|_（可选）_ 顶层助焊扩展|
|[topSolderMask?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivesoldermaskandpastemaskexpansion.topsoldermask.html)|number|_（可选）_ 顶层阻焊扩展|
