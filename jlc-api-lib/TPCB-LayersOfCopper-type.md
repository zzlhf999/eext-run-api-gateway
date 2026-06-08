---
created: 2026-06-07T18:02:25 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersofcopper.html
author: 
---

# TPCB_LayersOfCopper type

> ## Excerpt
> Home > TPCB_LayersOfCopper

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [TPCB\_LayersOfCopper](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersofcopper.html)

铜箔所属层

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersofcopper.html#%E7%AD%BE%E5%90%8D)

typescript

```
type TPCB_LayersOfCopper = TPCB_LayersOfInner | EPCB_LayerId.TOP | EPCB_LayerId.BOTTOM;
```

## 引用 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersofcopper.html#%E5%BC%95%E7%94%A8)

[TPCB\_LayersOfInner](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersofinner.html), [EPCB\_LayerId.TOP](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html), [EPCB\_LayerId.BOTTOM](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.tpcb_layersofcopper.html#%E5%A4%87%E6%B3%A8)

此处为方便单层铜箔层设计，不包含 [EPCB\_LayerId.MULTI](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_layerid.html)
