---
created: 2026-06-07T15:23:07 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_projectitem.html
author: 
---

# IDMT_ProjectItem interface

> ## Excerpt
> Home > IDMT_ProjectItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IDMT\_ProjectItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_projectitem.html)

工程属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_projectitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface IDMT_ProjectItem extends IDMT_BriefProjectItem
```

**扩展自：**[IDMT\_BriefProjectItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_briefprojectitem.html)

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_projectitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[collaborationMode?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_projectitem.collaborationmode.html)|[EDMT\_ProjectCollaborationMode](https://prodocs.lceda.cn/cn/api/reference/pro-api.edmt_projectcollaborationmode.html)|_（可选）_ 工程协作模式|
|[data](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_projectitem.data.html)|Array<[IDMT\_BoardItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_boarditem.html)|[IDMT\_SchematicItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_schematicitem.html)|
|[description?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_projectitem.description.html)|string|_（可选）_ 描述|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_projectitem.name.html)|string|工程链接名称|
