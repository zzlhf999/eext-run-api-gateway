---
created: 2026-06-07T15:33:14 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.html
author: 
---

# IPCB_PrimitiveComponent class

> ## Excerpt
> Home > IPCB_PrimitiveComponent

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IPCB\_PrimitiveComponent](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.html)

器件图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class IPCB_PrimitiveComponent implements IPCB_Primitive
```

**实现自：**[IPCB\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getAllPins()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getallpins.html)|**_(BETA)_** 获取器件关联的所有焊盘|
|[getState\_AddIntoBom()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_addintobom.html)|获取属性状态：是否加入 BOM|
|[getState\_Component()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_component.html)|获取属性状态：关联库器件|
|[getState\_Designator()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_designator.html)|获取属性状态：位号|
|[getState\_Footprint()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_footprint.html)|获取属性状态：关联库封装|
|[getState\_Layer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_layer.html)|获取属性状态：层|
|[getState\_Manufacturer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_manufacturer.html)|获取属性状态：制造商|
|[getState\_ManufacturerId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_manufacturerid.html)|获取属性状态：制造商编号|
|[getState\_Model3D()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_model3d.html)|获取属性状态：关联库 3D 模型|
|[getState\_Name()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_name.html)|获取属性状态：名称|
|[getState\_OtherProperty()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_otherproperty.html)|获取属性状态：其它参数|
|[getState\_Pads()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_pads.html)|获取属性状态：焊盘|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveLock()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_primitivelock.html)|获取属性状态：是否锁定|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_Rotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_rotation.html)|获取属性状态：旋转角度|
|[getState\_Supplier()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_supplier.html)|获取属性状态：供应商|
|[getState\_SupplierId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_supplierid.html)|获取属性状态：供应商编号|
|[getState\_UniqueId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_uniqueid.html)|获取属性状态：唯一 ID|
|[getState\_X()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_x.html)|获取属性状态：坐标 X|
|[getState\_Y()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.getstate_y.html)|获取属性状态：坐标 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_AddIntoBom(addIntoBom)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_addintobom.html)|**_(BETA)_** 设置属性状态：是否加入 BOM|
|[setState\_Designator(designator)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_designator.html)|**_(BETA)_** 设置属性状态：位号|
|[setState\_Layer(layer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_layer.html)|**_(BETA)_** 设置属性状态：层|
|[setState\_Manufacturer(manufacturer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_manufacturer.html)|**_(BETA)_** 设置属性状态：制造商|
|[setState\_ManufacturerId(manufacturerId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_manufacturerid.html)|**_(BETA)_** 设置属性状态：制造商编号|
|[setState\_Name(name)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_name.html)|**_(BETA)_** 设置属性状态：名称|
|[setState\_OtherProperty(otherProperty)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_otherproperty.html)|**_(BETA)_** 设置属性状态：其它参数|
|[setState\_PrimitiveLock(primitiveLock)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_primitivelock.html)|**_(BETA)_** 设置属性状态：是否锁定|
|[setState\_Rotation(rotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_rotation.html)|**_(BETA)_** 设置属性状态：旋转角度|
|[setState\_Supplier(supplier)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_supplier.html)|**_(BETA)_** 设置属性状态：供应商|
|[setState\_SupplierId(supplierId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_supplierid.html)|**_(BETA)_** 设置属性状态：供应商编号|
|[setState\_UniqueId(uniqueId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_uniqueid.html)|**_(BETA)_** 设置属性状态：唯一 ID|
|[setState\_X(x)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_x.html)|**_(BETA)_** 设置属性状态：坐标 X|
|[setState\_Y(y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.setstate_y.html)|**_(BETA)_** 设置属性状态：坐标 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.ipcb_primitivecomponent.tosync.html)|将图元转换为同步图元|
