---
created: 2026-06-07T15:09:33 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_rightclickmenuitem.html
author: 
---

# ISYS_RightClickMenuItem interface

> ## Excerpt
> Home > ISYS_RightClickMenuItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISYS\_RightClickMenuItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_rightclickmenuitem.html)

右键菜单项

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_rightclickmenuitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ISYS_RightClickMenuItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_rightclickmenuitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[icon?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_rightclickmenuitem.icon.html)|string|_（可选）_ 菜单项图标|
|[id](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_rightclickmenuitem.id.html)|string|菜单项 ID，不可重复|
|[menuItems?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_rightclickmenuitem.menuitems.html)|Array<[ISYS\_RightClickMenuItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_rightclickmenuitem.html)|null>|
|[registerFn?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_rightclickmenuitem.registerfn.html)|string|_（可选）_ 注册方法名称（需要在扩展入口文件导出该方法）|
|[title?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_rightclickmenuitem.title.html)|string|_（可选）_ 菜单项标题|
