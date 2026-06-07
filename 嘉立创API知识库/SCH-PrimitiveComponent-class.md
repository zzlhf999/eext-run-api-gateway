---
created: 2026-06-07T15:24:04 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.html
author: 
---

# SCH_PrimitiveComponent class

> ## Excerpt
> Home > SCH_PrimitiveComponent

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SCH\_PrimitiveComponent](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.html)

原理图 & 符号 / 器件图元类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SCH_PrimitiveComponent implements ISCH_PrimitiveAPI
```

**实现自：**[ISCH\_PrimitiveAPI](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveapi.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[create(component, x, y, subPartName, rotation, mirror, addIntoBom, addIntoPcb)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.create.html)|**_(BETA)_** 创建器件|
|[createNetFlag(identification, net, x, y, rotation, mirror)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.createnetflag.html)|**_(BETA)_** 创建网络标识|
|[createNetPort(direction, net, x, y, rotation, mirror)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.createnetport.html)|**_(BETA)_** 创建网络端口|
|[createShortCircuitFlag(x, y, rotation, mirror)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.createshortcircuitflag.html)|**_(BETA)_** 创建短接标识|
|[delete(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.delete.html)|**_(BETA)_** 删除器件|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.get.html)|**_(BETA)_** 获取器件|
|[get(primitiveIds)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.get_1.html)|**_(BETA)_** 获取器件|
|[getAll(componentType, allSchematicPages)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.getall.html)|**_(BETA)_** 获取所有器件|
|[getAllPinsByPrimitiveId(primitiveId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.getallpinsbyprimitiveid.html)|**_(BETA)_** 获取器件关联的所有引脚|
|[getAllPrimitiveId(componentType, allSchematicPages)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.getallprimitiveid.html)|**_(BETA)_** 获取所有器件的图元 ID|
|[getAllPropertyNames()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.getallpropertynames.html)|**_(BETA)_** 获取所有器件的所有属性名称集合|
|[modify(primitiveId, property)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.modify.html)|**_(BETA)_** 修改器件|
|[placeComponentWithMouse(component, subPartName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.placecomponentwithmouse.html)|**_(BETA)_** 使用鼠标放置器件|
|[setNetFlagComponentUuid\_AnalogGround(component)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.setnetflagcomponentuuid_analogground.html)|**_(BETA)_** 设置在扩展 API 中 AnalogGround 网络标识关联的器件 UUID|
|[setNetFlagComponentUuid\_Ground(component)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.setnetflagcomponentuuid_ground.html)|**_(BETA)_** 设置在扩展 API 中 Ground 网络标识关联的器件 UUID|
|[setNetFlagComponentUuid\_Power(component)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.setnetflagcomponentuuid_power.html)|**_(BETA)_** 设置在扩展 API 中 Power 网络标识关联的器件 UUID|
|[setNetFlagComponentUuid\_ProtectGround(component)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.setnetflagcomponentuuid_protectground.html)|**_(BETA)_** 设置在扩展 API 中 ProtectGround 网络标识关联的器件 UUID|
|[setNetPortComponentUuid\_BI(component)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.setnetportcomponentuuid_bi.html)|**_(BETA)_** 设置在扩展 API 中 BI 网络端口关联的器件 UUID|
|[setNetPortComponentUuid\_IN(component)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.setnetportcomponentuuid_in.html)|**_(BETA)_** 设置在扩展 API 中 IN 网络端口关联的器件 UUID|
|[setNetPortComponentUuid\_OUT(component)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_primitivecomponent.setnetportcomponentuuid_out.html)|**_(BETA)_** 设置在扩展 API 中 OUT 网络端口关联的器件 UUID|
