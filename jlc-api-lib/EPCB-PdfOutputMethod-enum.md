---
created: 2026-06-07T17:59:17 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_pdfoutputmethod.html
author: 
---

# EPCB_PdfOutputMethod enum

> ## Excerpt
> Home > EPCB_PdfOutputMethod

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [EPCB\_PdfOutputMethod](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_pdfoutputmethod.html)

PDF 输出方式

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_pdfoutputmethod.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare enum EPCB_PdfOutputMethod
```

## 枚举成员 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.epcb_pdfoutputmethod.html#%E6%9E%9A%E4%B8%BE%E6%88%90%E5%91%98)

|成员|值|描述|
|---|---|---|
|MULTI\_PAGE\_PDF|`"A Multi Page PDF"`|单个多页 PDF|
|MULTIPLE\_SINGLE\_PAGE\_PDF|`"Multiple Single Page PDF"`|多个单页 PDF（将会输出包含所有分解图层 PDF 文件的压缩包）|
|SINGLE\_PAGE\_PDF|`"A Single Page PDF"`|单个单页 PDF（将会输出包含每层一个 PDF 文件的压缩包）|
