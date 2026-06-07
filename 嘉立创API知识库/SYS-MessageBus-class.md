---
created: 2026-06-07T15:05:19 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.html
author: 
---

# SYS_MessageBus class

> ## Excerpt
> Home > SYS_MessageBus

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SYS\_MessageBus](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.html)

系统 / 消息总线类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SYS_MessageBus
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[createPrivateMessageBus()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.createprivatemessagebus.html)|创建私有消息总线|
|[publish(topic, message)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.publish.html)|私有消息总线：发布消息|
|[publishPublic(topic, message)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.publishpublic.html)|公共消息总线：发布消息|
|[pull(topic, callbackFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.pull.html)|私有消息总线：拉消息|
|[pullAsync(topic)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.pullasync.html)|私有消息总线：拉消息 Promise 版本|
|[pullAsyncPublic(topic)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.pullasyncpublic.html)|公共消息总线：拉消息 Promise 版本|
|[pullPublic(topic, callbackFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.pullpublic.html)|公共消息总线：拉消息|
|[push(topic, message)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.push.html)|私有消息总线：推消息|
|[pushPublic(topic, message)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.pushpublic.html)|公共消息总线：推消息|
|[removePrivateMessageBus()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.removeprivatemessagebus.html)|移除私有消息总线|
|[rpcCall(topic, message, timeout)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.rpccall.html)|私有消息总线：调用 RPC 服务|
|[rpcCallPublic(topic, message, timeout)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.rpccallpublic.html)|公共消息总线：调用 RPC 服务|
|[rpcService(topic, callbackFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.rpcservice.html)|私有消息总线：注册 RPC 服务|
|[rpcServicePublic(topic, callbackFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.rpcservicepublic.html)|公共消息总线：注册 RPC 服务|
|[subscribe(topic, callbackFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.subscribe.html)|私有消息总线：订阅消息|
|[subscribeOnce(topic, callbackFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.subscribeonce.html)|私有消息总线：订阅单次消息|
|[subscribeOncePublic(topic, callbackFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.subscribeoncepublic.html)|公共消息总线：订阅单次消息|
|[subscribePublic(topic, callbackFn)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_messagebus.subscribepublic.html)|公共消息总线：订阅消息|
