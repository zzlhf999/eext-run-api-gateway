---
created: 2026-06-07T15:08:54 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_headermenusub1menuitem.html
author: 
---

# ISYS_HeaderMenuSub1MenuItem

> ## Excerpt
> Home > ISYS_HeaderMenuSub1MenuItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISYS\_HeaderMenuSub1MenuItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_headermenusub1menuitem.html)

顶部二级菜单项

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_headermenusub1menuitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ISYS_HeaderMenuSub1MenuItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_headermenusub1menuitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[icon?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_headermenusub1menuitem.icon.html)|string|_（可选）_ 菜单项图标|
|[id](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_headermenusub1menuitem.id.html)|string|菜单项 ID，不可重复|
|[menuItems?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_headermenusub1menuitem.menuitems.html)|Array<[ISYS\_HeaderMenuSub2MenuItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_headermenusub2menuitem.html)|null>|
|[registerFn?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_headermenusub1menuitem.registerfn.html)|string|_（可选）_ 注册方法名称（需要在扩展入口文件导出该方法）|
|[title](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_headermenusub1menuitem.title.html)|string|菜单项标题|
