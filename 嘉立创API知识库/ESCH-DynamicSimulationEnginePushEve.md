---
created: 2026-06-07T15:30:56 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_dynamicsimulationenginepusheventtype.html
author: 
---

# ESCH_DynamicSimulationEnginePushEve

> ## Excerpt
> Home > ESCH_DynamicSimulationEnginePushEventType

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ESCH\_DynamicSimulationEnginePushEventType](https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_dynamicsimulationenginepusheventtype.html)

动态仿真引擎推送事件类型

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_dynamicsimulationenginepusheventtype.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare enum ESCH_DynamicSimulationEnginePushEventType
```

## 枚举成员 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.esch_dynamicsimulationenginepusheventtype.html#%E6%9E%9A%E4%B8%BE%E6%88%90%E5%91%98)

|成员|值|描述|
|---|---|---|
|ENGINE\_ERROR|`"ENGINE_ERROR"`|错误|
|ENGINE\_LOG|`"ENGINE_LOG"`|实时日志|
|SESSION\_STATE|`"SESSION_STATE"`|状态变化（RUNNING/PAUSED/STOPPED...）|
|STREAM\_DATA|`"STREAM_DATA"`|实时数据帧（波形点/节点电压/内部量）|
|STREAM\_SNAPSHOT|`"STREAM_SNAPSHOT"`|一次快照（可选，用于 UI 刷新）|
