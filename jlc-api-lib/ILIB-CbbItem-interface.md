---
created: 2026-06-07T18:05:05 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.html
author: 
---

# ILIB_CbbItem interface

> ## Excerpt
> Home > ILIB_CbbItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_CbbItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.html)

复用模块属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_CbbItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[boards](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.boards.html)|Array<[IDMT\_BoardItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.html)\>|下属板子|
|[classification?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.classification.html)|[ILIB\_ClassificationIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_classificationindex.html)|Array<string>|
|[description?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.description.html)|string|_（可选）_ 描述|
|[libraryType](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.librarytype.html)|`readonly`|[ELIB\_LibraryType.CBB](https://prodocs.lceda.cn/cn/api/reference/pro-api.elib_librarytype.html)|库类型|
|[libraryUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.libraryuuid.html)|string|所属库 UUID|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.name.html)|string|复用模块名称|
|[uuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_cbbitem.uuid.html)|string|复用模块 UUID|
