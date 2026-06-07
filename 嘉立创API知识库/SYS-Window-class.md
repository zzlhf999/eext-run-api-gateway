---
created: 2026-06-07T15:05:56 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.html
author: 
---

# SYS_Window class

> ## Excerpt
> Home > SYS_Window

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SYS\_Window](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.html)

系统 / 窗口类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SYS_Window
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.html#%E5%A4%87%E6%B3%A8)

为了保证安全性，仅提供有限的窗口跳转与监听支持，更多操作请使用内联框架窗口 [SYS\_IFrame](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_iframe.html)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[addEventListener(type, listener, options)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.addeventlistener.html)|新增事件监听|
|[getCurrentTheme()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.getcurrenttheme.html)|获取当前主题|
|[getUrlAnchor()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.geturlanchor.html)|获取 URL 锚点|
|[getUrlParam(key)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.geturlparam.html)|获取 URL 参数|
|[open(url, target)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.open.html)|打开资源窗口|
|[openUI(uiName, args)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.openui.html)|打开 UI 窗口|
|[removeEventListener(removableObject)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.removeeventlistener.html)|移除事件监听|
|[urlPushState(url)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.urlpushstate.html)|追加新的 URL 历史记录栈信息|
|[urlReplaceState(url)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.urlreplacestate.html)|修改当前的 URL 历史记录栈信息|
