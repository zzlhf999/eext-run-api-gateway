---
created: 2026-06-07T15:08:10 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_filesystemfilelist.html
author: 
---

# ISYS_FileSystemFileList interface

> ## Excerpt
> Home > ISYS_FileSystemFileList

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISYS\_FileSystemFileList](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_filesystemfilelist.html)

文件系统文件路径

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_filesystemfilelist.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ISYS_FileSystemFileList
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_filesystemfilelist.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[fileName](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_filesystemfilelist.filename.html)|string|文件名（前后均无斜杠）|
|[fullPath](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_filesystemfilelist.fullpath.html)|string|完整路径，包含文件名的绝对路径|
|[isDirectory](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_filesystemfilelist.isdirectory.html)|boolean|是否为目录|
|[relativePath?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_filesystemfilelist.relativepath.html)|string|_（可选）_ 相对路径，不包含前面的传入路径和文件名（当没有传入路径时，不存在相对路径），且前后均无斜杠|
|[subFiles?](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_filesystemfilelist.subfiles.html)|Array<[ISYS\_FileSystemFileList](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_filesystemfilelist.html)\>|_（可选）_ 目录子文件|
