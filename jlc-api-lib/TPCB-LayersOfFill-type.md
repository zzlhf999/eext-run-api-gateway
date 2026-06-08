---
created: 2026-06-07T18:02:43 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersoffill.html
author: 
---

# TPCB_LayersOfFill type

> ## Excerpt
> Home > TPCB_LayersOfFill

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [TPCB\_LayersOfFill](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersoffill.html)

填充所属层

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersoffill.html#%E7%AD%BE%E5%90%8D)

typescript

```
type TPCB_LayersOfFill = TPCB_LayersOfCopper | TPCB_LayersOfCustom | EPCB_LayerId.TOP_SILKSCREEN | EPCB_LayerId.TOP_SOLDER_MASK | EPCB_LayerId.TOP_PASTE_MASK | EPCB_LayerId.TOP_ASSEMBLY | EPCB_LayerId.BOTTOM_SILKSCREEN | EPCB_LayerId.BOTTOM_SOLDER_MASK | EPCB_LayerId.BOTTOM_PASTE_MASK | EPCB_LayerId.BOTTOM_ASSEMBLY | EPCB_LayerId.DOCUMENT | EPCB_LayerId.MECHANICAL | EPCB_LayerId.MULTI;
```

## 引用 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersoffill.html#%E5%BC%95%E7%94%A8)

[TPCB\_LayersOfCopper](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersofcopper.html), [TPCB\_LayersOfCustom](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersofcustom.html), [EPCB\_LayerId.TOP\_SILKSCREEN](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.TOP\_SOLDER\_MASK](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.TOP\_PASTE\_MASK](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.TOP\_ASSEMBLY](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.BOTTOM\_SILKSCREEN](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.BOTTOM\_SOLDER\_MASK](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.BOTTOM\_PASTE\_MASK](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.BOTTOM\_ASSEMBLY](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.DOCUMENT](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.MECHANICAL](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.MULTI](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersoffill.html#%E5%A4%87%E6%B3%A8)

填充所属层为 [EPCB\_LayerId.MULTI](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html) 时代表挖槽区域
