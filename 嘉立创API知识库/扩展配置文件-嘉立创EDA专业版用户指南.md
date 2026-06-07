---
created: 2026-06-07T15:02:17 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/guide/extension-json.html
author: 
---

# 扩展配置文件 | 嘉立创EDA专业版用户指南

> ## Excerpt
> 为了定义扩展的属性以及扩展可以调用的各种功能，每个扩展的根目录下都应该拥有一个名为 extension.json 的扩展配置文件，它具有以下默认内容：

---
## 扩展配置文件 [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#%E6%89%A9%E5%B1%95%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)

为了定义扩展的属性以及扩展可以调用的各种功能，每个扩展的根目录下都应该拥有一个名为 `extension.json` 的扩展配置文件，它具有以下默认内容：

json

```
{
	"name": "pro-api-sdk",
	"uuid": "",
	"displayName": "PRO API SDK",
	"description": "嘉立创EDA & EasyEDA 专业版扩展 API 开发工具",
	"version": "1.0.0",
	"publisher": "JLCEDA <support@lceda.cn>",
	"engines": {
		"eda": "^2.3.0"
	},
	"license": "Apache-2.0",
	"repository": {
		"type": "extension-store",
		"url": ""
	},
	"categories": "Other",
	"keywords": ["SDK"],
	"images": {
		"logo": "./images/logo.png"
	},
	"homepage": "https://pro.lceda.cn",
	"bugs": "https://lceda.cn/page/feedback?originPage=other",
	"activationEvents": {},
	"entry": "./dist/index",
	"dependentExtensions": {},
	"headerMenus": {
		"home": [
			{
				"id": "API SDK",
				"title": "API SDK",
				"menuItems": [
					{
						"id": "About",
						"title": "About...",
						"registerFn": "about"
					}
				]
			}
		],
		"sch": [
			{
				"id": "API SDK",
				"title": "API SDK",
				"menuItems": [
					{
						"id": "About",
						"title": "About...",
						"registerFn": "about"
					}
				]
			}
		],
		"pcb": [
			{
				"id": "API SDK",
				"title": "API SDK",
				"menuItems": [
					{
						"id": "About",
						"title": "About...",
						"registerFn": "about"
					}
				]
			}
		]
	}
}
```

## name string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#name)

扩展名称。仅可包含小写英文字符 `a-z`、数字 `0-9` 与中划线 `-`，长度为 `5-30` 个字符。

## uuid string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#uuid)

UUID。扩展的唯一 ID，仅可包含小写英文字符 `a-z`、数字 `0-9`，长度为 `32` 个字符。

## displayName string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#displayname)

展示名称。

## description string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#description)

描述。

## version string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#version)

语义化版本号。格式为 `major.minor.patch`。

## publisher string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#publisher)

开发者信息。

## engines Object feature [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#engines)

扩展适配引擎。

### engines.eda string feature [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#engines-eda)

扩展适配嘉立创 EDA 专业版（线上）版本。

## license string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#license)

开源授权协议。建议前往 [Choose a License](https://choosealicense.com/) 为项目选择适配的开源协议。

## repository Object feature in working [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#repository)

扩展源代码仓库信息。

### repository.type string feature in working [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#repository-type)

源代码仓库类型。可选值为 `extension-store` `git` `mercurial` `svn` `ftp` `github` `gitlab` `gitlab-selfhosted` `gitee` `gitea` `bitbucket` `coding` `gnu-savannah` `gitbucket` `gogs`。

### repository.url string feature in working [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#repository-url)

源代码仓库 URL。

## categories string | Array<string> [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#categories)

扩展分类。可选值为 `Schematic` `Symbol` `PCB` `Footprint` `Panel` `Library` `Project` `Other`。

## keywords Array<string> [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#keywords)

关键词。

## images Object [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#images)

展示图。

### images.logo string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#images-logo)

图标。尺寸 `1:1`，PNG/JPEG 格式。绘制 LOGO 可以使用 [AutoDraw](https://www.autodraw.com/) 等 AI 生成工具，建议最少 `500×500` 大小。

### images.banner string feature [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#images-banner)

横幅。尺寸 `64:27`，用于扩展商店页面的展示，JPEG 格式。

## homepage string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#homepage)

主页。

## bugs string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#bugs)

漏洞反馈渠道。请填写一个正确的 URI。

## activationEvents Object feature in working [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#activationevents)

扩展激活方式。

## entry string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#entry)

入口文件。不建议修改，在 SDK 内已正确定义。

## dependentExtensions Object feature in working [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#dependentextensions)

依赖的其他扩展。支持使用扩展商店内扩展的 32 位 UUID（支持自动拉取），或用户自定义的扩展名称（需要手动上传）。

## headerMenus Object [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#headermenus)

扩展初始化时注册的头部菜单。

当前支持按照以下页面分别配置头部菜单：

json

```
{
	"headerMenus": {
		"home": [], 
		"blank": [],
		"sch": [],
		"symbol": [],
		"pcb": [],
		"footprint": [],
		"pcbView": [],
		"panel": [],
		"panelView": []
	}
}
```

### headerMenus\[\].id string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#headermenus-id)

菜单项 ID。必须唯一。

### headerMenus\[\].title string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#headermenus-title)

菜单项标题。

### headerMenus\[\].menuItems Object [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#headermenus-menuitems)

菜单项子项。最多可以嵌套两层子项。

`menuItems` 与 `registerFn` 冲突，同级项内只允许存在其一。

### headerMenus\[\].registerFn string [](https://prodocs.lceda.cn/cn/api/guide/extension-json.html#headermenus-registerfn)

菜单关联注册方法。此处的方法关联到在本扩展代码内导出的方法，你需要使用 `export` 将指定方法作为 `ES Module` 导出，并将其方法名填写于此处。

`menuItems` 与 `registerFn` 冲突，同级项内只允许存在其一。
