---
created: 2026-06-07T15:25:35 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.html
author: 
---

# ISCH_PrimitiveText class

> ## Excerpt
> Home > ISCH_PrimitiveText

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISCH\_PrimitiveText](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.html)

文本图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class ISCH_PrimitiveText implements ISCH_Primitive
```

**实现自：**[ISCH\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_AlignMode()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_alignmode.html)|获取属性状态：对齐模式|
|[getState\_Bold()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_bold.html)|获取属性状态：是否加粗|
|[getState\_Content()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_content.html)|获取属性状态：文本内容|
|[getState\_FontName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_fontname.html)|获取属性状态：字体名称|
|[getState\_FontSize()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_fontsize.html)|获取属性状态：字体大小|
|[getState\_Italic()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_italic.html)|获取属性状态：是否斜体|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_Rotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_rotation.html)|获取属性状态：旋转角度|
|[getState\_TextColor()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_textcolor.html)|获取属性状态：文本颜色|
|[getState\_UnderLine()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_underline.html)|获取属性状态：是否加下划线|
|[getState\_X()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_x.html)|获取属性状态：坐标 X|
|[getState\_Y()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.getstate_y.html)|获取属性状态：坐标 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_AlignMode(alignMode)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_alignmode.html)|**_(BETA)_** 设置属性状态：对齐模式|
|[setState\_Bold(bold)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_bold.html)|**_(BETA)_** 设置属性状态：是否加粗|
|[setState\_Content(content)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_content.html)|**_(BETA)_** 设置属性状态：文本内容|
|[setState\_FontName(fontName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_fontname.html)|**_(BETA)_** 设置属性状态：字体名称|
|[setState\_FontSize(fontSize)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_fontsize.html)|**_(BETA)_** 设置属性状态：字体大小|
|[setState\_Italic(italic)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_italic.html)|**_(BETA)_** 设置属性状态：是否斜体|
|[setState\_Rotation(rotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_rotation.html)|**_(BETA)_** 设置属性状态：旋转角度|
|[setState\_TextColor(textColor)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_textcolor.html)|**_(BETA)_** 设置属性状态：文本颜色|
|[setState\_UnderLine(underLine)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_underline.html)|**_(BETA)_** 设置属性状态：是否加下划线|
|[setState\_X(x)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_x.html)|**_(BETA)_** 设置属性状态：坐标 X|
|[setState\_Y(y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.setstate_y.html)|**_(BETA)_** 设置属性状态：坐标 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitivetext.tosync.html)|将图元转换为同步图元|
