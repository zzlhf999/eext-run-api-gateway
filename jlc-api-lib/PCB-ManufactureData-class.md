---
created: 2026-06-07T15:31:32 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.html
author: 
---

# PCB_ManufactureData class

> ## Excerpt
> Home > PCB_ManufactureData

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_ManufactureData](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.html)

PCB & 封装 / 生产资料类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_ManufactureData
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.html#%E5%A4%87%E6%B3%A8)

获取当前 PCB 的生产资料文件及快捷下单

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[deleteBomTemplate(template)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.deletebomtemplate.html)|**_(BETA)_** 删除 BOM 模板|
|[get3DFile(fileName, fileType, element, modelMode, autoGenerateModels)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.get3dfile.html)|**_(BETA)_** 获取 3D 模型文件|
|[get3DShellFile(fileName, fileType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.get3dshellfile.html)|**_(BETA)_** 获取 3D 外壳文件|
|[getAltiumDesignerFile(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getaltiumdesignerfile.html)|**_(BETA)_** 获取 Altium Designer 文件|
|[getAutoLayoutJsonFile(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getautolayoutjsonfile.html)|**_(BETA)_** 获取自动布局文件（JSON）|
|[getAutoRouteJsonFile(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getautoroutejsonfile.html)|**_(BETA)_** 获取自动布线文件（JSON）|
|[getAutoRouteJsonFileForJRouter(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getautoroutejsonfileforjrouter.html)|**_(BETA)_** 获取 JRouter 专用自动布线文件（JSON）|
|[getBomFile(fileName, fileType, template, filterOptions, statistics, property, columns)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getbomfile.html)|**_(BETA)_** 获取 BOM 文件|
|[getBomTemplateFile(template)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getbomtemplatefile.html)|**_(BETA)_** 获取 BOM 模板文件|
|[getBomTemplates()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getbomtemplates.html)|**_(BETA)_** 获取 BOM 模板列表|
|[getDsnFile(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getdsnfile.html)|**_(BETA)_** 获取自动布线文件（DSN）|
|[getDxfFile(fileName, layers, objects)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getdxffile.html)|**_(BETA)_** 获取 DXF 文件|
|[getFlyingProbeTestFile(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getflyingprobetestfile.html)|**_(BETA)_** 获取飞针测试文件|
|[getGerberFile(fileName, colorSilkscreen, unit, digitalFormat, other, layers, objects)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getgerberfile.html)|**_(BETA)_** 获取 PCB 制版文件（Gerber）|
|[getIdxFile(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getidxfile.html)|**_(BETA)_** 获取 IDX 文件|
|[getIpcD356AFile(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getipcd356afile.html)|**_(BETA)_** 获取 IPC-D-356A 文件|
|[getManufactureData()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getmanufacturedata.html)|**_(BETA)_** 导出制造文件|
|[getNetlistFile(fileName, netlistType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getnetlistfile.html)|**_(BETA)_** 获取网表文件（Netlist）|
|[getOpenDatabaseDoublePlusFile(fileName, unit, otherData, layers, objects)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getopendatabasedoubleplusfile.html)|**_(BETA)_** 获取 ODB++ 文件|
|[getPadsFile(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getpadsfile.html)|**_(BETA)_** 获取 PADS 文件|
|[getPcbInfoFile(fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getpcbinfofile.html)|**_(BETA)_** 获取 PCB 信息文件|
|[getPdfFile(fileName, outputMethod, contentConfig, watermark, graphPageConfig)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getpdffile.html)|**_(BETA)_** 获取 PDF 文件|
|[getPickAndPlaceFile(fileName, fileType, unit)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.getpickandplacefile.html)|**_(BETA)_** 获取坐标文件（PickAndPlace）|
|[getTestPointFile(fileName, fileType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.gettestpointfile.html)|**_(BETA)_** 获取测试点报告文件|
|[place3DShellOrder(interactive, ignoreWarning)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.place3dshellorder.html)|**_(BETA)_** 3D 外壳下单|
|[placeComponentsOrder(interactive, ignoreWarning)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.placecomponentsorder.html)|**_(BETA)_** 元件下单|
|[placePcbOrder(interactive, ignoreWarning)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.placepcborder.html)|**_(BETA)_** PCB 下单|
|[placeSmtComponentsOrder(interactive, ignoreWarning)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.placesmtcomponentsorder.html)|**_(BETA)_** SMT 元件下单|
|[uploadBomTemplateFile(templateFile, template)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_manufacturedata.uploadbomtemplatefile.html)|**_(BETA)_** 上传 BOM 模板文件|
