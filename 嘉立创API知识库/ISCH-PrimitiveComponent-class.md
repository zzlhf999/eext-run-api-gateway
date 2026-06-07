---
created: 2026-06-07T15:25:08 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.html
author: 
---

# ISCH_PrimitiveComponent class

> ## Excerpt
> Home > ISCH_PrimitiveComponent

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISCH\_PrimitiveComponent](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.html)

器件图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class ISCH_PrimitiveComponent implements ISCH_Primitive
```

**实现自：**[ISCH\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.html#%E5%A4%87%E6%B3%A8)

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[async](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.async.html)|`protected`|boolean|异步|
|[designator?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.designator.html)|`protected`|string|_（可选）_ Component 属性：位号|
|[mirror](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.mirror.html)|`protected`|boolean|是否镜像|
|[name?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.name.html)|`protected`|string|_（可选）_ Component 属性：名称|
|[otherProperty?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.otherproperty.html)|`protected`|{ \[key: string\]: string|number|
|[primitiveId?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.primitiveid.html)|`protected`|string|_（可选）_ 图元 ID|
|[rotation](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.rotation.html)|`protected`|number|旋转角度|
|[x](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.x.html)|`protected`|number|坐标 X|
|[y](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.y.html)|`protected`|number|坐标 Y|

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_AddIntoBom()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_addintobom.html)|获取属性状态：是否加入 BOM|
|[getState\_AddIntoPcb()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_addintopcb.html)|获取属性状态：是否转到 PCB|
|[getState\_Component()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_component.html)|获取属性状态：关联库器件|
|[getState\_ComponentType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_componenttype.html)|获取属性状态：器件类型|
|[getState\_Designator()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_designator.html)|获取属性状态：位号|
|[getState\_Footprint()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_footprint.html)|获取属性状态：关联库封装|
|[getState\_Manufacturer()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_manufacturer.html)|获取属性状态：制造商|
|[getState\_ManufacturerId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_manufacturerid.html)|获取属性状态：制造商编号|
|[getState\_Mirror()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_mirror.html)|获取属性状态：是否镜像|
|[getState\_Name()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_name.html)|获取属性状态：名称|
|[getState\_Net()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_net.html)|获取属性状态：网络名称|
|[getState\_OtherProperty()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_otherproperty.html)|获取属性状态：其它参数|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_Rotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_rotation.html)|获取属性状态：旋转角度|
|[getState\_SubPartName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_subpartname.html)|获取属性状态：子部件名称|
|[getState\_Supplier()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_supplier.html)|获取属性状态：供应商|
|[getState\_SupplierId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_supplierid.html)|获取属性状态：供应商编号|
|[getState\_Symbol()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_symbol.html)|获取属性状态：关联库符号|
|[getState\_UniqueId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_uniqueid.html)|获取属性状态：唯一 ID|
|[getState\_X()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_x.html)|获取属性状态：坐标 X|
|[getState\_Y()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.getstate_y.html)|获取属性状态：坐标 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_AddIntoBom(addIntoBom)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_addintobom.html)|**_(BETA)_** 设置属性状态：是否加入 BOM|
|[setState\_AddIntoPcb(addIntoPcb)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_addintopcb.html)|**_(BETA)_** 设置属性状态：是否转到 PCB|
|[setState\_Designator(designator)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_designator.html)|**_(BETA)_** 设置属性状态：位号|
|[setState\_Manufacturer(manufacturer)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_manufacturer.html)|**_(BETA)_** 设置属性状态：制造商|
|[setState\_ManufacturerId(manufacturerId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_manufacturerid.html)|**_(BETA)_** 设置属性状态：制造商编号|
|[setState\_Mirror(mirror)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_mirror.html)|**_(BETA)_** 设置属性状态：是否镜像|
|[setState\_Name(name)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_name.html)|**_(BETA)_** 设置属性状态：名称|
|[setState\_Net(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_net.html)|**_(BETA)_** 设置属性状态：网络名称|
|[setState\_OtherProperty(otherProperty)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_otherproperty.html)|**_(BETA)_** 设置属性状态：其它参数|
|[setState\_Rotation(rotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_rotation.html)|**_(BETA)_** 设置属性状态：旋转角度|
|[setState\_Supplier(supplier)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_supplier.html)|**_(BETA)_** 设置属性状态：供应商|
|[setState\_SupplierId(supplierId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_supplierid.html)|**_(BETA)_** 设置属性状态：供应商编号|
|[setState\_UniqueId(uniqueId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_uniqueid.html)|**_(BETA)_** 设置属性状态：唯一 ID|
|[setState\_X(x)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_x.html)|**_(BETA)_** 设置属性状态：坐标 X|
|[setState\_Y(y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.setstate_y.html)|**_(BETA)_** 设置属性状态：坐标 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivecomponent.tosync.html)|将图元转换为同步图元|
