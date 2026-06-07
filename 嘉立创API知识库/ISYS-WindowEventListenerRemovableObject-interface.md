---
created: 2026-06-07T15:09:37 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_windoweventlistenerremovableobject.html
author: 
---

# ISYS_WindowEventListenerRemovableOb

> ## Excerpt
> Home > ISYS_WindowEventListenerRemovableObject

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISYS\_WindowEventListenerRemovableObject](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_windoweventlistenerremovableobject.html)

窗口事件监听可移除对象

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_windoweventlistenerremovableobject.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ISYS_WindowEventListenerRemovableObject
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_windoweventlistenerremovableobject.html#%E5%A4%87%E6%B3%A8)

本对象从 [addEventListener](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.addeventlistener.html) 获取，并可用于移除创建的事件监听，仅需将其传入 [removeEventListener](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_window.removeeventlistener.html)

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_windoweventlistenerremovableobject.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[listener](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_windoweventlistenerremovableobject.listener.html)|(ev: any) => any|
|[options?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_windoweventlistenerremovableobject.options.html)|{ capture?: boolean; }|_(Optional)_|
|[type](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_windoweventlistenerremovableobject.type.html)|[ESYS\_WindowEventType](https://prodocs.lceda.cn/cn/api/reference/pro-api.esys_windoweventtype.html)|
