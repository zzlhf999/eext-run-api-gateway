---
created: 2026-06-07T18:05:20 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.html
author: 
---

# ILIB_DeviceAssociationItem

> ## Excerpt
> Home > ILIB_DeviceAssociationItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_DeviceAssociationItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.html)

器件关联符号、封装属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_DeviceAssociationItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[footprint?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.footprint.html)|{ uuid: string; libraryUuid: string; }|_（可选）_ 封装|
|[footprintUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.footprintuuid.html)|string|封装 UUID|
|[images?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.images.html)|Array<string>|_(Optional)_|
|[symbol](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.symbol.html)|{ type: [ELIB\_SymbolType](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_symboltype.html); uuid: string; libraryUuid: string; }|符号|
|[symbolType](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.symboltype.html)|[ELIB\_SymbolType](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_symboltype.html)|符号类型|
|[symbolUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.symboluuid.html)|string|符号 UUID|
