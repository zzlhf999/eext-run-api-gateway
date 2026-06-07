---
created: 2026-06-07T15:22:47 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.html
author: 
---

# IDMT_EditorSplitScreenItem

> ## Excerpt
> Home > IDMT_EditorSplitScreenItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IDMT\_EditorSplitScreenItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.html)

编辑器分屏属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface IDMT_EditorSplitScreenItem
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.html#%E5%A4%87%E6%B3%A8)

[tabs](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.tabs.html) 和 [children](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.children.html) 并不同时存在，当 [tabs](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.tabs.html) 存在时，代表不存在分屏，[children](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.children.html) 将为 `undefined`

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[children?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.children.html)|Array<[IDMT\_EditorSplitScreenItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.html)\>|_（可选）_ 子分屏|
|[direction?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.direction.html)|[EDMT\_EditorSplitScreenDirection](https://prodocs.lceda.cn/cn/api/reference/pro-api.edmt_editorsplitscreendirection.html)|_（可选）_ 分屏方向|
|[fatherId?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.fatherid.html)|string|_（可选）_ 父级分屏 ID|
|[id](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.id.html)|string|分屏 ID|
|[tabs?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editorsplitscreenitem.tabs.html)|Array<[IDMT\_EditorTabItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_editortabitem.html)\>|_（可选）_ 分屏内标签页|
