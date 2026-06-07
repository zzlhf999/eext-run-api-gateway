---
created: 2026-06-07T15:10:04 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.html
author: 
---

# DMT_EditorControl class

> ## Excerpt
> Home > DMT_EditorControl

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [DMT\_EditorControl](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.html)

文档树 / 编辑器控制类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class DMT_EditorControl
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.html#%E5%A4%87%E6%B3%A8)

此处编辑器控制基于当前已打开的工程设计下的图页，其它任何 `documentUuid` 都将被认为是不存在的文档页

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[activateDocument(tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.activatedocument.html)|激活文档|
|[activateSplitScreen(splitScreenId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.activatesplitscreen.html)|激活分屏|
|[closeDocument(tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.closedocument.html)|关闭文档|
|[createSplitScreen(splitScreenType, tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.createsplitscreen.html)|创建分屏|
|[generateIndicatorMarkers(markers, color, lineWidth, zoom, tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.generateindicatormarkers.html)|**_(BETA)_** 生成指示标记|
|[getCurrentRenderedAreaImage(tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.getcurrentrenderedareaimage.html)|**_(BETA)_** 获取画布渲染区域图像|
|[getSplitScreenIdByTabId(tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.getsplitscreenidbytabid.html)|使用标签页 ID 获取分屏 ID|
|[getSplitScreenTree()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.getsplitscreentree.html)|获取编辑器分屏属性树|
|[getTabsBySplitScreenId(splitScreenId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.gettabsbysplitscreenid.html)|获取指定分屏 ID 下的所有标签页|
|[mergeAllDocumentFromSplitScreen()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.mergealldocumentfromsplitscreen.html)|合并所有分屏|
|[moveDocumentToSplitScreen(tabId, splitScreenId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.movedocumenttosplitscreen.html)|将文档移动到指定分屏|
|[openDocument(documentUuid, splitScreenId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.opendocument.html)|打开文档|
|[openLibraryDocument(libraryUuid, libraryType, uuid, splitScreenId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.openlibrarydocument.html)|**_(BETA)_** 打开库符号、封装文档|
|[removeIndicatorMarkers(tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.removeindicatormarkers.html)|**_(BETA)_** 移除指示标记|
|[tileAllDocumentToSplitScreen()](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.tilealldocumenttosplitscreen.html)|平铺所有文档|
|[zoomTo(x, y, scaleRatio, tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.zoomto.html)|**_(BETA)_** 缩放到坐标|
|[zoomToAllPrimitives(tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.zoomtoallprimitives.html)|**_(BETA)_** 缩放到所有图元（适应全部）|
|[zoomToRegion(left, right, top, bottom, tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.zoomtoregion.html)|**_(BETA)_** 缩放到区域|
|[zoomToSelectedPrimitives(tabId)](https://prodocs.lceda.cn/cn/api/reference/pro-api.dmt_editorcontrol.zoomtoselectedprimitives.html)|**_(BETA)_** 缩放到已选中图元（适应选中）|
