---
created: 2026-06-07T15:06:07 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_importprojectboardoutlinesource.html
author: 
---

# ESYS_ImportProjectBoardOutlineSourc

> ## Excerpt
> Home > ESYS_ImportProjectBoardOutlineSource

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ESYS\_ImportProjectBoardOutlineSource](https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_importprojectboardoutlinesource.html)

导入工程板边框来源

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_importprojectboardoutlinesource.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare enum ESYS_ImportProjectBoardOutlineSource
```

## 枚举成员 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_importprojectboardoutlinesource.html#%E6%9E%9A%E4%B8%BE%E6%88%90%E5%91%98)

|成员|值|描述|
|---|---|---|
|FROM\_KEEPOUT\_LAYER|`"keepout"`|从 Keepout 层|
|FROM\_MECHANICAL\_LAYER\_1|`"mechanical"`|从机械层 1|

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_importprojectboardoutlinesource.html#%E5%A4%87%E6%B3%A8)

仅 `fileType` 为 `Altium Designer` 或 `Protel` 时才可以指定该属性，否则将被忽略
