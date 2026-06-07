---
created: 2026-06-07T15:05:01 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.html
author: 
---

# SYS_I18n class

> ## Excerpt
> Home > SYS_I18n

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [SYS\_I18n](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.html)

系统 / 多语言类

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class SYS_I18n
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.html#%E5%A4%87%E6%B3%A8)

使用多语言系统展示多语言文本

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[addLanguageChangedEventListener(id, callFn, onlyOnce)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.addlanguagechangedeventlistener.html)|新增语言切换事件监听|
|[getAllSupportedLanguages()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.getallsupportedlanguages.html)|查询所有支持的语言|
|[getCurrentLanguage()](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.getcurrentlanguage.html)|获取当前语言环境|
|[importMultilingual(language, source)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.importmultilingual.html)|导入多语言|
|[importMultilingualLanguage(namespace, language, source)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.importmultilinguallanguage.html)|导入多语言：指定命名空间和语言|
|[importMultilingualNamespace(namespace, source)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.importmultilingualnamespace.html)|导入多语言：指定命名空间|
|[isEventListenerAlreadyExist(id)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.iseventlisteneralreadyexist.html)|查询事件监听是否存在|
|[isLanguageSupported(language)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.islanguagesupported.html)|检查语言是否受支持|
|[removeEventListener(id)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.removeeventlistener.html)|移除事件监听|
|[text(tag, namespace, language, args)](https://prodocs.lceda.cn/cn/api/reference/pro-api.sys_i18n.text.html)|输出语言文本|
