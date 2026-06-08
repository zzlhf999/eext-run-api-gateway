---
created: 2026-06-07T15:31:23 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.html
author: 
---

# PCB_Event class

> ## Excerpt
> Home > PCB_Event

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_Event](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.html)

PCB & 封装 / 事件类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_Event
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.html#%E5%A4%87%E6%B3%A8)

注册事件回调

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[addCrossProbeSelectEventListener(id, callFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.addcrossprobeselecteventlistener.html)|**_(BETA)_** 新增交叉选择事件监听|
|[addMouseEventListener(id, eventType, callFn, onlyOnce)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.addmouseeventlistener.html)|**_(BETA)_** 新增鼠标事件监听|
|[addNetEventListener(id, eventType, callFn, onlyOnce)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.addneteventlistener.html)|**_(BETA)_** 新增网络事件监听|
|[addPrimitiveEventListener(id, eventType, callFn, onlyOnce)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.addprimitiveeventlistener.html)|**_(BETA)_** 新增图元事件监听|
|[addRealTimeDrcResultEventListener(id, eventType, callFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.addrealtimedrcresulteventlistener.html)|**_(BETA)_** 新增实时 DRC 结果事件监听|
|[isEventListenerAlreadyExist(id)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.iseventlisteneralreadyexist.html)|查询事件监听是否存在|
|[removeEventListener(id)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_event.removeeventlistener.html)|移除事件监听|
