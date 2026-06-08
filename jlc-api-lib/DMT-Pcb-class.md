---
created: 2026-06-07T15:21:27 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.html
author: 
---

# DMT_Pcb class

> ## Excerpt
> Home > DMT_Pcb

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [DMT\_Pcb](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.html)

文档树 / PCB 管理类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class DMT_Pcb
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.html#%E5%A4%87%E6%B3%A8)

在当前打开的工程内进行 PCB 管理的相关操作

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[copyPcb(pcbUuid, boardName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.copypcb.html)|复制 PCB|
|[createPcb(boardName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.createpcb.html)|创建 PCB|
|[deletePcb(pcbUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.deletepcb.html)|删除 PCB|
|[getAllPcbsInfo()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.getallpcbsinfo.html)|获取工程内所有 PCB 的详细属性|
|[getCurrentPcbInfo()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.getcurrentpcbinfo.html)|获取当前 PCB 的详细属性|
|[getPcbInfo(pcbUuid)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.getpcbinfo.html)|获取 PCB 的详细属性|
|[modifyPcbName(pcbUuid, pcbName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_pcb.modifypcbname.html)|修改 PCB 名称|
