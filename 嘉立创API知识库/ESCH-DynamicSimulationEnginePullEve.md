---
created: 2026-06-07T15:26:17 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_dynamicsimulationenginepulleventtype.html
author: 
---

# ESCH_DynamicSimulationEnginePullEve

> ## Excerpt
> Home > ESCH_DynamicSimulationEnginePullEventType

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ESCH\_DynamicSimulationEnginePullEventType](https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_dynamicsimulationenginepulleventtype.html)

动态仿真引擎拉取事件类型

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_dynamicsimulationenginepulleventtype.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare enum ESCH_DynamicSimulationEnginePullEventType
```

## 枚举成员 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_dynamicsimulationenginepulleventtype.html#%E6%9E%9A%E4%B8%BE%E6%88%90%E5%91%98)

|成员|值|描述|
|---|---|---|
|COMPONENT\_UPDATE|`"COMPONENT_UPDATE"`|更新元件属性|
|SESSION\_PAUSE|`"SESSION_PAUSE"`|暂停|
|SESSION\_RESUME|`"SESSION_RESUME"`|恢复|
|SESSION\_START|`"SESSION_START"`|开始动态仿真会话|
|SESSION\_STATE\_QUERY|`"SESSION_STATE_QUERY"`|查询动态仿真状态|
|SESSION\_STOP|`"SESSION_STOP"`|停止并释放资源|
|SPEED\_SET|`"SPEED_SET"`|设置速度|
