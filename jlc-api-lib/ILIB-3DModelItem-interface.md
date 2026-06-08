---
created: 2026-06-07T18:04:59 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_3dmodelitem.html
author: 
---

# ILIB_3DModelItem interface

> ## Excerpt
> Home > ILIB_3DModelItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_3DModelItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_3dmodelitem.html)

3D 模型属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_3dmodelitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_3DModelItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_3dmodelitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[classification?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_3dmodelitem.classification.html)|[ILIB\_ClassificationIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.html)|Array<string>|
|[description?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_3dmodelitem.description.html)|string|_（可选）_ 描述|
|[libraryType](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_3dmodelitem.librarytype.html)|`readonly`|[ELIB\_LibraryType.MODEL](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_librarytype.html)|库类型|
|[libraryUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_3dmodelitem.libraryuuid.html)|string|所属库 UUID|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_3dmodelitem.name.html)|string|3D 模型名称|
|[uuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_3dmodelitem.uuid.html)|string|3D 模型 UUID|
