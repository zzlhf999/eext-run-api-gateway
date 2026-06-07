---
created: 2026-06-07T15:21:23 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.html
author: 
---

# DMT_Schematic class

> ## Excerpt
> Home > DMT_Schematic

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [DMT\_Schematic](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.html)

文档树 / 原理图管理类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class DMT_Schematic
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.html#%E5%A4%87%E6%B3%A8)

在当前打开的工程内进行原理图管理的相关操作

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[copySchematic(schematicUuid, boardName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.copyschematic.html)|**_(BETA)_** 复制原理图|
|[copySchematicPage(schematicPageUuid, schematicUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.copyschematicpage.html)|**_(BETA)_** 复制原理图图页|
|[createSchematic(boardName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.createschematic.html)|**_(BETA)_** 创建原理图|
|[createSchematicPage(schematicUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.createschematicpage.html)|**_(BETA)_** 创建原理图图页|
|[deleteSchematic(schematicUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.deleteschematic.html)|**_(BETA)_** 删除原理图|
|[deleteSchematicPage(schematicPageUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.deleteschematicpage.html)|**_(BETA)_** 删除原理图图页|
|[getAllSchematicPagesInfo()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.getallschematicpagesinfo.html)|**_(BETA)_** 获取工程内所有原理图图页的详细属性|
|[getAllSchematicsInfo()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.getallschematicsinfo.html)|**_(BETA)_** 获取工程内所有原理图的详细属性|
|[getCurrentSchematicAllSchematicPagesInfo()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.getcurrentschematicallschematicpagesinfo.html)|**_(BETA)_** 获取当前原理图内所有原理图图页的详细属性|
|[getCurrentSchematicInfo()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.getcurrentschematicinfo.html)|**_(BETA)_** 获取当前原理图的详细属性|
|[getCurrentSchematicPageInfo()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.getcurrentschematicpageinfo.html)|**_(BETA)_** 获取当前原理图图页的详细属性|
|[getSchematicInfo(schematicUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.getschematicinfo.html)|**_(BETA)_** 获取原理图的详细属性|
|[getSchematicPageInfo(schematicPageUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.getschematicpageinfo.html)|**_(BETA)_** 获取原理图图页的详细属性|
|[modifySchematicName(schematicUuid, schematicName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.modifyschematicname.html)|**_(BETA)_** 修改原理图名称|
|[modifySchematicPageName(schematicPageUuid, schematicPageName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.modifyschematicpagename.html)|**_(BETA)_** 修改原理图图页名称|
|[modifySchematicPageTitleBlock(showTitleBlock, titleBlockData)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.modifyschematicpagetitleblock.html)|**_(BETA)_** 修改原理图图页明细表|
|[reorderSchematicPages(schematicUuid, schematicPageItemsArray)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_schematic.reorderschematicpages.html)|**_(BETA)_** 重新排序原理图图页|
