---
created: 2026-06-07T15:05:52 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_websocket.html
author: 
---

# SYS_WebSocket class

> ## Excerpt
> Home > SYS_WebSocket

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SYS\_WebSocket](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_websocket.html)

系统 / WebSocket 类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_websocket.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SYS_WebSocket
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_websocket.html#%E5%A4%87%E6%B3%A8)

与 WebSocket 服务器交互

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_websocket.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[close(id, code, reason, extensionUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_websocket.close.html)|关闭 WebSocket 连接|
|[register(id, serviceUri, receiveMessageCallFn, connectedCallFn, protocols)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_websocket.register.html)|注册 WebSocket 连接|
|[send(id, data, extensionUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_websocket.send.html)|向 WebSocket 服务器发送数据|
