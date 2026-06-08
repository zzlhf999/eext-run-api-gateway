---
created: 2026-06-07T18:05:17 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.html
author: 
---

# ILIB_DeviceItem interface

> ## Excerpt
> Home > ILIB_DeviceItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_DeviceItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.html)

器件属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_DeviceItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[association](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.association.html)|[ILIB\_DeviceAssociationItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceassociationitem.html)|关联|
|[classification?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.classification.html)|[ILIB\_ClassificationIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.html)|Array<string>|
|[description?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.description.html)|string|_（可选）_ 描述|
|[libraryType](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.librarytype.html)|`readonly`|[ELIB\_LibraryType.DEVICE](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_librarytype.html)|库类型|
|[libraryUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.libraryuuid.html)|string|所属库 UUID|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.name.html)|string|器件名称|
|[property](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.property.html)|[ILIB\_DeviceExtendPropertyItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceextendpropertyitem.html)|扩展属性|
|[subPartNames](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.subpartnames.html)|\[\]|子部件名称数组|
|[uuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_deviceitem.uuid.html)|string|器件 UUID|
