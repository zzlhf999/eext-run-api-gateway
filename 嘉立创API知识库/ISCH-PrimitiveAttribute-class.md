---
created: 2026-06-07T15:24:54 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.html
author: 
---

# ISCH_PrimitiveAttribute class

> ## Excerpt
> Home > ISCH_PrimitiveAttribute

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISCH\_PrimitiveAttribute](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.html)

属性图元

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.html#%E7%AD%BE%E5%90%8D)

typescript

```
declare class ISCH_PrimitiveAttribute implements ISCH_Primitive
```

**实现自：**[ISCH\_Primitive](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitive.html)

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.html#%E5%A4%87%E6%B3%A8)

## 方法 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.html#%E6%96%B9%E6%B3%95)

|方法名|修饰符|描述|
|---|---|---|
|[done()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.done.html)|**_(BETA)_** 将对图元的更改应用到画布|
|[getState\_AlignMode()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_alignmode.html)|获取属性状态：对齐模式|
|[getState\_Bold()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_bold.html)|获取属性状态：是否加粗|
|[getState\_Color()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_color.html)|获取属性状态：文本颜色|
|[getState\_FillColor()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_fillcolor.html)|获取属性状态：填充颜色|
|[getState\_FontName()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_fontname.html)|获取属性状态：字体名称|
|[getState\_FontSize()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_fontsize.html)|获取属性状态：字体大小|
|[getState\_Italic()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_italic.html)|获取属性状态：是否斜体|
|[getState\_Key()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_key.html)|获取属性状态：键|
|[getState\_KeyVisible()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_keyvisible.html)|获取属性状态：键是否显示|
|[getState\_ParentPrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_parentprimitiveid.html)|获取属性状态：父图元 ID|
|[getState\_PrimitiveId()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_primitiveid.html)|获取属性状态：图元 ID|
|[getState\_PrimitiveType()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_primitivetype.html)|获取属性状态：图元类型|
|[getState\_Rotation()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_rotation.html)|获取属性状态：旋转角度|
|[getState\_UnderLine()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_underline.html)|获取属性状态：是否加下划线|
|[getState\_Value()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_value.html)|获取属性状态：值|
|[getState\_ValueVisible()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_valuevisible.html)|获取属性状态：值是否显示|
|[getState\_X()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_x.html)|获取属性状态：坐标 X|
|[getState\_Y()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.getstate_y.html)|获取属性状态：坐标 Y|
|[isAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.isasync.html)|查询图元是否为异步图元|
|[reset()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.reset.html)|**_(BETA)_** 将异步图元重置为当前画布状态|
|[setState\_AlignMode(alignMode)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_alignmode.html)|**_(BETA)_** 设置属性状态：对齐模式|
|[setState\_Bold(bold)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_bold.html)|**_(BETA)_** 设置属性状态：是否加粗|
|[setState\_Color(color)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_color.html)|**_(BETA)_** 设置属性状态：文本颜色|
|[setState\_FillColor(fillColor)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_fillcolor.html)|**_(BETA)_** 设置属性状态：填充颜色|
|[setState\_FontName(fontName)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_fontname.html)|**_(BETA)_** 设置属性状态：字体名称|
|[setState\_FontSize(fontSize)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_fontsize.html)|**_(BETA)_** 设置属性状态：字体大小|
|[setState\_Italic(italic)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_italic.html)|**_(BETA)_** 设置属性状态：是否斜体|
|[setState\_Key(key)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_key.html)|**_(BETA)_** 设置属性状态：键|
|[setState\_KeyVisible(keyVisible)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_keyvisible.html)|**_(BETA)_** 设置属性状态：键是否显示|
|[setState\_Rotation(rotation)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_rotation.html)|**_(BETA)_** 设置属性状态：旋转角度|
|[setState\_UnderLine(underLine)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_underline.html)|**_(BETA)_** 设置属性状态：是否加下划线|
|[setState\_Value(value)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_value.html)|**_(BETA)_** 设置属性状态：值|
|[setState\_ValueVisible(valueVisible)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_valuevisible.html)|**_(BETA)_** 设置属性状态：值是否显示|
|[setState\_X(x)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_x.html)|**_(BETA)_** 设置属性状态：坐标 X|
|[setState\_Y(y)](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.setstate_y.html)|**_(BETA)_** 设置属性状态：坐标 Y|
|[toAsync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.toasync.html)|将图元转换为异步图元|
|[toSync()](https://prodocs.lceda.cn/cn/api/reference/pro-api.isch_primitiveattribute.tosync.html)|将图元转换为同步图元|
