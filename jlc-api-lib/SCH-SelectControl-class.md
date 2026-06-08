---
created: 2026-06-07T15:24:39 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.html
author: 
---

# SCH_SelectControl class

> ## Excerpt
> Home > SCH_SelectControl

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SCH\_SelectControl](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.html)

原理图 & 符号 / 选择控制类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SCH_SelectControl
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.html#%E5%A4%87%E6%B3%A8)

获取或操作选择的元素

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[clearSelected()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.clearselected.html)|清除选中|
|[doCrossProbeSelect(components, pins, nets, highlight, select)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.docrossprobeselect.html)|进行交叉选择|
|[doSelectPrimitives(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.doselectprimitives.html)|使用图元 ID 选中图元|
|[getAllSelectedPrimitives\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.getallselectedprimitives_primitiveid.html)|**_(BETA)_** 查询所有已选中图元的图元 ID|
|[getAllSelectedPrimitives()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.getallselectedprimitives.html)|**_(BETA)_** 查询所有已选中图元的图元对象|
|[getCurrentMousePosition()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.getcurrentmouseposition.html)|**_(BETA)_** 获取当前鼠标在画布上的位置|
|[getSelectedPrimitives\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.getselectedprimitives_primitiveid.html)|查询选中图元的图元 ID|
|[getSelectedPrimitives()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_selectcontrol.getselectedprimitives.html)|**_(BETA)_** 查询选中图元的所有参数|
