---
created: 2026-06-07T15:31:14 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.html
author: 
---

# PCB_Document class

> ## Excerpt
> Home > PCB_Document

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_Document](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.html)

PCB & 封装 / 文档操作类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_Document
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.html#%E5%A4%87%E6%B3%A8)

对设计文档总体进行的操作

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[convertCanvasOriginToDataOrigin(x, y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.convertcanvasorigintodataorigin.html)|输入画布坐标返回该坐标对应的数据坐标|
|[convertDataOriginToCanvasOrigin(x, y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.convertdataorigintocanvasorigin.html)|输入数据坐标返回该坐标对应的画布坐标|
|[getCalculatingRatlineStatus()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.getcalculatingratlinestatus.html)|获取当前飞线计算功能状态|
|[getCanvasOrigin()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.getcanvasorigin.html)|获取画布原点相对于数据原点的偏移坐标|
|[getCurrentFilterConfiguration()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.getcurrentfilterconfiguration.html)|**_(BETA)_** 获取当前画布过滤器配置|
|[getPrimitiveAtPoint(x, y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.getprimitiveatpoint.html)|**_(BETA)_** 获取坐标点的图元|
|[getPrimitivesInRegion(left, right, top, bottom, leftToRight)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.getprimitivesinregion.html)|**_(BETA)_** 获取区域内所有图元|
|[importAutoLayoutJsonFile(autoLayoutFile)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.importautolayoutjsonfile.html)|**_(BETA)_** 导入自动布局文件（JSON）|
|[importAutoRouteJsonFile(autoRouteFile)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.importautoroutejsonfile.html)|**_(BETA)_** 导入自动布线文件（JSON）|
|[importAutoRouteSesFile(autoRouteFile)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.importautoroutesesfile.html)|**_(BETA)_** 导入自动布线文件（SES）|
|[importChanges(uuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.importchanges.html)|从原理图导入变更|
|[navigateToCoordinates(x, y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.navigatetocoordinates.html)|定位到画布坐标|
|[navigateToRegion(left, right, top, bottom)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.navigatetoregion.html)|**_(BETA)_** 定位到画布区域|
|[save(uuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.save.html)|保存文档|
|[setCanvasOrigin(offsetX, offsetY)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.setcanvasorigin.html)|设置画布原点相对于数据原点的偏移坐标|
|[startCalculatingRatline()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.startcalculatingratline.html)|启动飞线计算功能|
|[stopCalculatingRatline()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.stopcalculatingratline.html)|停止飞线计算功能|
|[zoomToBoardOutline()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_document.zoomtoboardoutline.html)|**_(BETA)_** 缩放到板框（适应板框）|
