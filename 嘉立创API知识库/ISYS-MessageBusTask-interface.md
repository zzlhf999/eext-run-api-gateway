---
created: 2026-06-07T15:09:27 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_messagebustask.html
author: 
---

# ISYS_MessageBusTask interface

> ## Excerpt
> Home > ISYS_MessageBusTask

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISYS\_MessageBusTask](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_messagebustask.html)

消息总线任务

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_messagebustask.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ISYS_MessageBusTask
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_messagebustask.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[cancel](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_messagebustask.cancel.html)|() => void|调用以取消任务|
|[execute](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_messagebustask.execute.html)|(message: any) => Promise<void>|任务处理|
|[running](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_messagebustask.running.html)|() => boolean|检查运行状态|
