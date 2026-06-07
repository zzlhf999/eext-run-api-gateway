---
created: 2026-06-07T15:22:55 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.html
author: 
---

# IDMT_FolderItem interface

> ## Excerpt
> Home > IDMT_FolderItem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [IDMT\_FolderItem](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.html)

文件夹属性

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface IDMT_FolderItem
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[childrenFoldersUuid?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.childrenfoldersuuid.html)|Array<string>|_（可选）_ 子文件夹 UUID 列表|
|[description?](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.description.html)|string|_（可选）_ 文件夹描述|
|[itemType](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.itemtype.html)|`readonly`|[EDMT\_ItemType.FOLDER](https://prodocs.lceda.cn/cn/api/reference/pro-api.edmt_itemtype.html)|项目类型|
|[name](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.name.html)|string|文件夹名称|
|[parentFolderUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.parentfolderuuid.html)|string|父文件夹 UUID|
|[teamUuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.teamuuid.html)|string|所属团队 UUID|
|[uuid](https://prodocs.lceda.cn/cn/api/reference/pro-api.idmt_folderitem.uuid.html)|string|文件夹 UUID|
