---
created: 2026-06-07T15:23:38 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_event.html
author: 
---

# SCH_Event class

> ## Excerpt
> Home > SCH_Event

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SCH\_Event](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_event.html)

原理图 & 符号 / 事件类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_event.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SCH_Event
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_event.html#%E5%A4%87%E6%B3%A8)

注册事件回调

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_event.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[addMouseEventListener(id, eventType, callFn, onlyOnce)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_event.addmouseeventlistener.html)|新增鼠标事件监听|
|[addPrimitiveEventListener(id, eventType, callFn, onlyOnce)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_event.addprimitiveeventlistener.html)|**_(BETA)_** 新增图元事件监听|
|[addSimulationEnginePullEventListener(id, eventType, callFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_event.addsimulationenginepulleventlistener.html)|**_(BETA)_** 注册仿真引擎拉取事件监听|
|[isEventListenerAlreadyExist(id)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_event.iseventlisteneralreadyexist.html)|查询事件监听是否存在|
|[removeEventListener(id)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sch_event.removeeventlistener.html)|移除事件监听|
