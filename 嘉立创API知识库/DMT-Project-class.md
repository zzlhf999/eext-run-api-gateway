---
created: 2026-06-07T15:21:02 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.html
author: 
---

# DMT_Project class

> ## Excerpt
> Home > DMT_Project

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [DMT\_Project](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.html)

文档树 / 工程管理类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class DMT_Project
```

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[createProject(projectFriendlyName, projectName, teamUuid, folderUuid, description, collaborationMode)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.createproject.html)|**_(BETA)_** 创建工程|
|[getAllProjectsUuid(teamUuid, folderUuid, workspaceUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.getallprojectsuuid.html)|获取所有工程的 UUID|
|[getCurrentProjectInfo()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.getcurrentprojectinfo.html)|获取当前工程的详细属性|
|[getProjectInfo(projectUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.getprojectinfo.html)|获取工程属性|
|[moveProjectToFolder(projectUuid, folderUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.moveprojecttofolder.html)|移动工程到文件夹|
|[openProject(projectUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_project.openproject.html)|打开工程|
