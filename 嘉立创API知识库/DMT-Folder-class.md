---
created: 2026-06-07T15:10:18 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.html
author: 
---

# DMT_Folder class

> ## Excerpt
> Home > DMT_Folder

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [DMT\_Folder](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.html)

文档树 / 文件夹类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class DMT_Folder
```

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[createFolder(folderName, teamUuid, parentFolderUuid, description)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.createfolder.html)|**_(BETA)_** 创建文件夹|
|[deleteFolder(teamUuid, folderUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.deletefolder.html)|删除文件夹|
|[getAllFoldersUuid(teamUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.getallfoldersuuid.html)|获取所有文件夹的 UUID|
|[getFolderInfo(teamUuid, folderUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.getfolderinfo.html)|获取文件夹详细属性|
|[modifyFolderDescription(teamUuid, folderUuid, description)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.modifyfolderdescription.html)|**_(BETA)_** 修改文件夹描述|
|[modifyFolderName(teamUuid, folderUuid, folderName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.modifyfoldername.html)|修改文件夹名称|
|[moveFolderToFolder(teamUuid, folderUuid, parentFolderUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_folder.movefoldertofolder.html)|移动文件夹|
