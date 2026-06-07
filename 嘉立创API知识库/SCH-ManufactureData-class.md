---
created: 2026-06-07T15:23:42 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.html
author: 
---

# SCH_ManufactureData class

> ## Excerpt
> Home > SCH_ManufactureData

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SCH\_ManufactureData](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.html)

原理图 & 符号 / 生产资料类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SCH_ManufactureData
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.html#%E5%A4%87%E6%B3%A8)

获取当前原理图图页的生产资料文件及快捷下单

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[getAssemblyVariantsConfigs()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.getassemblyvariantsconfigs.html)|**_(BETA)_** 获取装配体变量配置列表|
|[getBomFile(fileName, fileType, template, filterOptions, statistics, property, columns, assemblyVariantsConfig)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.getbomfile.html)|**_(BETA)_** 获取 BOM 文件|
|[getExportDocumentFile(fileName, fileType, typeSpecificParams, object, objectSpecificParams)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.getexportdocumentfile.html)|**_(BETA)_** 获取导出文档文件|
|[getNetlistFile(fileName, netlistType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.getnetlistfile.html)|**_(BETA)_** 获取网表文件（Netlist）|
|[getSimulationNetlistFile(fileName, netlistType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.getsimulationnetlistfile.html)|**_(BETA)_** 获取仿真网表文件|
|[placeComponentsOrder(interactive, ignoreWarning)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.placecomponentsorder.html)|**_(BETA)_** 元件下单|
|[placeSmtComponentsOrder(interactive, ignoreWarning)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_manufacturedata.placesmtcomponentsorder.html)|**_(BETA)_** SMT 元件下单|
