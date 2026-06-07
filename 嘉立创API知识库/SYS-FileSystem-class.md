---
created: 2026-06-07T15:04:38 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.html
author: 
---

# SYS_FileSystem class

> ## Excerpt
> Home > SYS_FileSystem

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SYS\_FileSystem](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.html)

系统 / 文件系统交互类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SYS_FileSystem
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[deleteFileInFileSystem(uri, force)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.deletefileinfilesystem.html)|**_(BETA)_** 删除文件系统内的文件|
|[getDocumentsPath()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.getdocumentspath.html)|**_(BETA)_** 获取文档目录路径|
|[getEdaPath()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.getedapath.html)|**_(BETA)_** 获取 EDA 文档目录路径|
|[getExtensionFile(uri)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.getextensionfile.html)|获取扩展内的文件|
|[getLibrariesPaths()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.getlibrariespaths.html)|**_(BETA)_** 获取库目录路径|
|[getProjectsPaths()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.getprojectspaths.html)|**_(BETA)_** 获取工程目录路径|
|[listFilesOfFileSystem(folderPath, recursive)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.listfilesoffilesystem.html)|**_(BETA)_** 查看文件系统路径下的文件列表|
|[openReadFileDialog(filenameExtensions, multiFiles)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.openreadfiledialog.html)|**_(BETA)_** 打开读入文件窗口|
|[openReadFileDialog(filenameExtensions, multiFiles)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.openreadfiledialog_1.html)|**_(BETA)_** 打开读入文件窗口|
|[readFileFromFileSystem(uri)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.readfilefromfilesystem.html)|**_(BETA)_** 从文件系统读取文件|
|[saveFile(fileData, fileName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.savefile.html)|保存文件|
|[saveFileToFileSystem(uri, fileData, fileName, force)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_filesystem.savefiletofilesystem.html)|**_(BETA)_** 向文件系统写入文件|
