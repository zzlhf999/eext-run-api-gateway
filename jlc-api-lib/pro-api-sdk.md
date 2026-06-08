---
created: 2026-06-07T15:03:07 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/guide/ancillary-projects/pro-api-sdk.html
author: 
---

# pro-api-sdk

> ## Excerpt
> 嘉立创EDA & EasyEDA 专业版扩展 API 开发工具

---
嘉立创EDA & EasyEDA 专业版扩展 API 开发工具

[![GitHub Repo Stars](pro-api-sdk/pro-api-sdk.svg)](https://github.com/easyeda/pro-api-sdk) [![GitHub Issues](pro-api-sdk/pro-api-sdk.1.svg)](https://github.com/easyeda/pro-api-sdk/issues) [![GitHub Repo Size](pro-api-sdk/pro-api-sdk.2.svg)](https://github.com/easyeda/pro-api-sdk) [![GitHub License](pro-api-sdk/pro-api-sdk.3.idunno)](https://choosealicense.com/licenses/apache-2.0/) [![NPM Version](pro-api-sdk/29247cc9-c18a-46cd-8df2-bcfd141af59f.svg)](https://www.npmjs.com/package/@jlceda/pro-api-types) [![NPM Downloads](pro-api-sdk/c8c1a6c5-139f-4865-8972-1c926f8142ca.svg)](https://www.npmjs.com/package/@jlceda/pro-api-types)

NOTE

详细开发文档请访问：[https://prodocs.lceda.cn/cn/api/guide/](https://prodocs.lceda.cn/cn/api/guide/)

## 进入开发 [](https://prodocs.lceda.cn/cn/api/guide/ancillary-projects/pro-api-sdk.html#%E8%BF%9B%E5%85%A5%E5%BC%80%E5%8F%91)

本开发工具组包含了用于开发 [嘉立创EDA专业版](https://pro.lceda.cn/) 扩展包的所有环境和工具，并内置了 Prettier 和 ESLint 的推荐规则。

1.  克隆 [pro-api-sdk](https://github.com/easyeda/pro-api-sdk) 项目仓库到本地
    
    Gitee:
    
    shell
    
    ```
    git clone --depth=1 https://gitee.com/jlceda/pro-api-sdk.git
    ```
    
    GitHub:
    
    shell
    
    ```
    git clone --depth=1 https://github.com/easyeda/pro-api-sdk.git
    ```
    
2.  初始化开发环境（安装依赖）
    
    shell
    
    ```
    npm install
    ```
    
3.  进行些许变更 ...
    
4.  编译扩展包
    
    shell
    
    ```
    npm run build
    ```
    
5.  在 嘉立创EDA专业版 中安装生成在 `./build/dist/` 下的扩展包
    

## 开源许可 [](https://prodocs.lceda.cn/cn/api/guide/ancillary-projects/pro-api-sdk.html#%E5%BC%80%E6%BA%90%E8%AE%B8%E5%8F%AF)

[![GitHub License](pro-api-sdk/pro-api-sdk.4.svg)](https://choosealicense.com/licenses/apache-2.0/)

本开发工具组使用 [Apache License 2.0](https://choosealicense.com/licenses/apache-2.0/) 开源许可协议，你仅可以将 **嘉立创EDA**、**EasyEDA** 商标信息用于依托于本工具组开发的扩展包的 **功能描述部分** 和 **开源发布的标题部分**。
