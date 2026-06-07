---
created: 2026-06-07T15:04:34 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.html
author: 
---

# SYS_FileManager class

> ## Excerpt
> Home > SYS_FileManager

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SYS\_FileManager](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.html)

系统 / 文件管理类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SYS_FileManager
```

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[extractLibInfo(data)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.extractlibinfo.html)|提取文件内的库配置信息|
|[extractProjectInfo(data)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.extractprojectinfo.html)|提取文件内的工程配置信息|
|[getCbbFileByCbbUuid(cbbUuid, libraryUuid, props)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.getcbbfilebycbbuuid.html)|**_(BETA)_** 使用复用模块 UUID 获取复用模块文件|
|[getDeviceFileByDeviceUuid(deviceUuid, libraryUuid, fileType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.getdevicefilebydeviceuuid.html)|使用器件 UUID 获取器件文件|
|[getDocumentFile(fileName, password, fileType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.getdocumentfile.html)|获取文档文件|
|[getDocumentFootprintSources()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.getdocumentfootprintsources.html)|**_(BETA)_** 获取文档封装源码|
|[getDocumentSource()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.getdocumentsource.html)|**_(BETA)_** 获取文档源码|
|[getFootprintFileByFootprintUuid(footprintUuid, libraryUuid, fileType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.getfootprintfilebyfootprintuuid.html)|**_(BETA)_** 使用封装 UUID 获取封装文件|
|[getPanelLibraryFileByPanelLibraryUuid(panelLibraryUuid, libraryUuid, fileType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.getpanellibraryfilebypanellibraryuuid.html)|**_(BETA)_** 使用面板库 UUID 获取面板库文件|
|[getProjectFile(fileName, password, fileType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.getprojectfile.html)|获取工程文件|
|[getProjectFileByProjectUuid(projectUuid, fileName, password, fileType)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.getprojectfilebyprojectuuid.html)|**_(BETA)_** 使用工程 UUID 获取工程文件|
|[importProjectByProjectFile(projectFile, fileType, props, saveTo, librariesImportSetting)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.importprojectbyprojectfile.html)|**_(BETA)_** 使用工程文件导入工程|
|[importProjectByProjectFile(projectFile, fileType, props, saveTo, librariesImportSetting)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.importprojectbyprojectfile_1.html)|**_(BETA)_** 使用工程文件导入工程|
|[setDocumentSource(source)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filemanager.setdocumentsource.html)|**_(BETA)_** 修改文档源码|
