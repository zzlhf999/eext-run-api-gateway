---
created: 2026-06-07T18:06:04 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.html
author: 
---

# ILIB_ExtendLibraryUserIndex

> ## Excerpt
> Home > ILIB_ExtendLibraryUserIndex

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ILIB\_ExtendLibraryUserIndex](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.html)

外部库用户索引

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ILIB_ExtendLibraryUserIndex
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.html#%E5%A4%87%E6%B3%A8)

支持外部库使用名称或关联的嘉立创 EDA 系统内用户 UUID 作为用户的唯一 ID 索引

如若希望关联嘉立创 EDA 的用户，请传入该用户的 UUID，将会自动读取用户的名称（如若用户存在）

如若仅希望显示用户名称，可以传入 `name` 字段

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[name?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.name.html)|string|_（可选）_ 用户名称|
|[uuid?](https://prodocs.lceda.cn/cn/api/reference/pro-api.ilib_extendlibraryuserindex.uuid.html)|string|_（可选）_ 嘉立创 EDA 系统内的用户 UUID|
