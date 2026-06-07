---
created: 2026-06-07T15:06:27 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_importprojectviasoldermaskexpansion.html
author: 
---

# ESYS_ImportProjectViaSolderMaskExpa

> ## Excerpt
> Home > ESYS_ImportProjectViaSolderMaskExpansion

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ESYS\_ImportProjectViaSolderMaskExpansion](https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_importprojectviasoldermaskexpansion.html)

导入工程过孔阻焊扩展

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_importprojectviasoldermaskexpansion.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare enum ESYS_ImportProjectViaSolderMaskExpansion
```

## 枚举成员 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_importprojectviasoldermaskexpansion.html#%E6%9E%9A%E4%B8%BE%E6%88%90%E5%91%98)

|成员|值|描述|
|---|---|---|
|ALL\_COVER\_OIL|`"cover"`|全部盖油|
|FOLLOW\_ORIGINAL\_SETTING|`"custom"`|跟随源设置|

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_importprojectviasoldermaskexpansion.html#%E5%A4%87%E6%B3%A8)

仅 `fileType` 为 `Altium Designer` 或 `Protel` 时才可以指定该属性，否则将被忽略
