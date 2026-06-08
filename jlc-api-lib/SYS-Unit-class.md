---
created: 2026-06-07T15:05:49 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.html
author: 
---

# SYS_Unit class

> ## Excerpt
> Home > SYS_Unit

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SYS\_Unit](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.html)

系统 / 单位类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SYS_Unit
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.html#%E5%A4%87%E6%B3%A8)

控制系统数据单位与单位转换基础函数，当前原理图数据单位跨度等效为 `10mil` 或 `0.01inch`，PCB 数据单位跨度等效为 `mil`

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[getFrontendDataUnit()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.getfrontenddataunit.html)|**_(BETA)_** 获取 EDA 前端数据单位跨度|
|[inchToMil(inch, numberOfDecimals)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.inchtomil.html)|单位转换：英寸到密尔|
|[inchToMm(inch, numberOfDecimals)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.inchtomm.html)|单位转换：英寸到毫米|
|[milToInch(mil, numberOfDecimals)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.miltoinch.html)|单位转换：密尔到英寸|
|[milToMm(mil, numberOfDecimals)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.miltomm.html)|单位转换：密尔到毫米|
|[mmToInch(mm, numberOfDecimals)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.mmtoinch.html)|单位转换：毫米到英寸|
|[mmToMil(mm, numberOfDecimals)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_unit.mmtomil.html)|单位转换：毫米到密尔|
