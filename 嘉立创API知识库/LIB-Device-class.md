---
created: 2026-06-07T18:03:33 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.html
author: 
---

# LIB_Device class

> ## Excerpt
> Home > LIB_Device

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [LIB\_Device](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.html)

综合库 / 器件类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class LIB_Device
```

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[copy(deviceUuid, libraryUuid, targetLibraryUuid, targetClassification, newDeviceName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.copy.html)|**_(BETA)_** 复制器件|
|[create(libraryUuid, deviceName, classification, association, description, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.create.html)|**_(BETA)_** 创建器件|
|[delete(deviceUuid, libraryUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.delete.html)|**_(BETA)_** 删除器件|
|[get(deviceUuid, libraryUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.get.html)|**_(BETA)_** 获取器件的所有属性|
|[getByLcscIds(lcscIds, libraryUuid, allowMultiMatch)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.getbylcscids.html)|**_(BETA)_** 使用立创 C 编号获取器件|
|[getByLcscIds(lcscIds, libraryUuid, allowMultiMatch)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.getbylcscids_1.html)|**_(BETA)_** 使用立创 C 编号批量获取器件|
|[modify(deviceUuid, libraryUuid, deviceName, classification, association, description, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.modify.html)|**_(BETA)_** 修改器件|
|[search(key, libraryUuid, classification, symbolType, itemsOfPage, page)](https://prodocs.lceda.cn/cn/api/reference/pro-api.lib_device.search.html)|**_(BETA)_** 搜索器件|
