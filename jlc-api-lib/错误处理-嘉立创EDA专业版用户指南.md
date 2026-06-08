---
created: 2026-06-07T15:02:33 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/guide/error-handling.html
author: 
---

# 错误处理 | 嘉立创EDA专业版用户指南

> ## Excerpt
> 当遇到由扩展引发的异常导致你无法通过正常途径移除扩展（比如顶部菜单栏数据损坏或被遮罩，或卸载返回错误）时，你可以在嘉立创 EDA 专业版编辑器的 URL 内添加 safetyMode=true 参数以全局禁用扩展和脚本系统：

---
## 错误处理 [](https://prodocs.lceda.cn/cn/api/guide/error-handling.html#%E9%94%99%E8%AF%AF%E5%A4%84%E7%90%86)

## 全局禁用扩展和脚本系统 [](https://prodocs.lceda.cn/cn/api/guide/error-handling.html#%E5%85%A8%E5%B1%80%E7%A6%81%E7%94%A8%E6%89%A9%E5%B1%95%E5%92%8C%E8%84%9A%E6%9C%AC%E7%B3%BB%E7%BB%9F)

当遇到由扩展引发的异常导致你无法通过正常途径移除扩展（比如顶部菜单栏数据损坏或被遮罩，或卸载返回错误）时，你可以在嘉立创 EDA 专业版编辑器的 URL 内添加 `safetyMode=true` 参数以全局禁用扩展和脚本系统：

diff

```
- https://pro.lceda.cn/editor
+ https://pro.lceda.cn/editor?safetyMode=true
```

TIP

如果你使用的是客户端，可以按三次快捷键 F12 打开开发人员工具，并在控制台内输入：

javascript

```
window.location.href = 'https://client/editor?safetyMode=true';
```

即可全局禁用扩展和脚本系统。

TIP

如果你希望同时进入调试模式，可以再添加 `cll=debug` 参数：

diff

```
- https://pro.lceda.cn/editor?safetyMode=true
+ https://pro.lceda.cn/editor?safetyMode=true&cll=debug
```

## 全局移除所有扩展 [](https://prodocs.lceda.cn/cn/api/guide/error-handling.html#%E5%85%A8%E5%B1%80%E7%A7%BB%E9%99%A4%E6%89%80%E6%9C%89%E6%89%A9%E5%B1%95)

DANGER

**这是一个危险操作！** 你的所有已安装扩展和独立脚本将被移除且无法恢复，仅在确定是由扩展引发的严重错误且无法通过常规手段解决时，才应使用此方法。

灭霸模式开关

diff

```
- https://pro.lceda.cn/editor
+ https://pro.lceda.cn/editor?DANGEROUS_OPERATION_DeleteExtensionStorage=true
```
