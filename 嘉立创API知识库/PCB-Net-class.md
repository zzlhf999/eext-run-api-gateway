---
created: 2026-06-07T15:31:41 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.html
author: 
---

# PCB_Net class

> ## Excerpt
> Home > PCB_Net

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [PCB\_Net](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.html)

PCB & 封装 / 网络类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class PCB_Net
```

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[getAllNetName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.getallnetname.html)|获取所有网络的网络名称|
|[getAllNets()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.getallnets.html)|**_(BETA)_** 获取所有网络的详细信息|
|[getAllNetsName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.getallnetsname.html)|获取所有网络的网络名称|
|[getAllPrimitivesByNet(net, primitiveTypes)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.getallprimitivesbynet.html)|**_(BETA)_** 获取关联指定网络的所有图元|
|[getNet(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.getnet.html)|**_(BETA)_** 获取指定网络的详细信息|
|[getNetColor(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.getnetcolor.html)|**_(BETA)_** 获取指定网络的颜色|
|[getNetLength(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.getnetlength.html)|获取指定网络的长度|
|[getNetlist(type)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.getnetlist.html)|获取网表|
|[highlightNet(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.highlightnet.html)|**_(BETA)_** 高亮网络|
|[selectNet(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.selectnet.html)|**_(BETA)_** 选中网络|
|[setNetColor(net, color)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.setnetcolor.html)|**_(BETA)_** 设置指定网络的颜色|
|[setNetlist(type, netlist)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.setnetlist.html)|更新网表|
|[unhighlightAllNets()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.unhighlightallnets.html)|**_(BETA)_** 取消高亮所有网络|
|[unhighlightNet(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.unhighlightnet.html)|**_(BETA)_** 取消高亮网络|
|[unselectAllNets()](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.unselectallnets.html)|**_(BETA)_** 取消选中所有网络|
|[unselectNet(net)](https://prodocs.lceda.cn/cn/api/reference/pro-api.pcb_net.unselectnet.html)|**_(BETA)_** 取消选中网络|
