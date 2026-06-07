---
created: 2026-06-07T18:05:30 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.html
author: 
---

# ILIB_DeviceSearchItem interface

> ## Excerpt
> Home > ILIB_DeviceSearchItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_DeviceSearchItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.html)

搜索到的器件属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_DeviceSearchItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[classification?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.classification.html)|[ILIB\_ClassificationIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.html)|Array<string>|
|[description?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.description.html)|string|_（可选）_ 描述|
|[footprint?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.footprint.html)|{ name: string; uuid: string; libraryUuid: string; }|_（可选）_ 关联封装|
|[footprintName?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.footprintname.html)|string|_（可选）_ 关联封装名称|
|[footprintUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.footprintuuid.html)|string|关联封装 UUID|
|[imageUuid?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.imageuuid.html)|string|_（可选）_ 关联图片 UUID|
|[jlcInventory?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.jlcinventory.html)|number|_（可选）_ 嘉立创库存|
|[jlcLibraryCategory?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.jlclibrarycategory.html)|[ELIB\_DeviceJlcLibraryCategory](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_devicejlclibrarycategory.html)|_（可选）_ 嘉立创库类别|
|[jlcPrice?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.jlcprice.html)|number|_（可选）_ 嘉立创价格|
|[lcscInventory?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.lcscinventory.html)|number|_（可选）_ 立创商城库存|
|[lcscPrice?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.lcscprice.html)|number|_（可选）_ 立创商城价格|
|[libraryUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.libraryuuid.html)|string|所属库 UUID|
|[manufacturer?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.manufacturer.html)|string|_（可选）_ 制造商|
|[manufacturerId?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.manufacturerid.html)|string|_（可选）_ 制造商编号|
|[model3D?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.model3d.html)|{ name: string; uuid: string; libraryUuid: string; }|_（可选）_ 关联 3D 模型|
|[model3DName?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.model3dname.html)|string|_（可选）_ 关联 3D 模型名称|
|[model3DUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.model3duuid.html)|string|关联 3D 模型 UUID|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.name.html)|string|器件名称|
|[ordinal](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.ordinal.html)|number|排序|
|[otherProperty?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.otherproperty.html)|{ \[key: string\]: boolean|number|
|[supplier?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.supplier.html)|string|_（可选）_ 供应商|
|[supplierId?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.supplierid.html)|string|_（可选）_ 供应商编号|
|[symbol](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.symbol.html)|{ name: string; uuid: string; libraryUuid: string; }|关联符号|
|[symbolName](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.symbolname.html)|string|关联符号名称|
|[symbolUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.symboluuid.html)|string|关联符号 UUID|
|[uuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_devicesearchitem.uuid.html)|string|器件 UUID|
