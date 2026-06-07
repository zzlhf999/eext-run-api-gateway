---
created: 2026-06-07T15:21:10 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.html
author: 
---

# DMT_Board class

> ## Excerpt
> Home > DMT_Board

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [DMT\_Board](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.html)

文档树 / 板子管理类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class DMT_Board
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.html#%E5%A4%87%E6%B3%A8)

在当前打开的工程内进行板子管理的相关操作

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[copyBoard(sourceBoardName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.copyboard.html)|复制板子|
|[createBoard(schematicUuid, pcbUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.createboard.html)|**_(BETA)_** 创建板子|
|[deleteBoard(boardName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.deleteboard.html)|删除板子|
|[getAllBoardsInfo()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.getallboardsinfo.html)|获取工程内所有板子的详细属性|
|[getBoardInfo(boardName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.getboardinfo.html)|获取板子的详细属性|
|[getCurrentBoardInfo()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.getcurrentboardinfo.html)|获取当前板子的详细属性|
|[modifyBoardName(originalBoardName, boardName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_board.modifyboardname.html)|修改板子名称|
