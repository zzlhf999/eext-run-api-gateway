---
created: 2026-06-07T15:08:06 (UTC +08:00)
tags: []
source: https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialoginterface.html
author: 
---

# ISYS_ReactComponentizationDialogInt

> ## Excerpt
> Home > ISYS_ReactComponentizationDialogInterface

---
[Home](https://prodocs.lceda.cn/cn/api/reference/pro-api.html) > [ISYS\_ReactComponentizationDialogInterface](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialoginterface.html)

> This API is provided as an alpha preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

React 组件化弹出窗口接口

## 签名 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialoginterface.html#%E7%AD%BE%E5%90%8D)

typescript

```
interface ISYS_ReactComponentizationDialogInterface
```

## 备注 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialoginterface.html#%E5%A4%87%E6%B3%A8)

此接口提供了创建 React 组件化弹出窗口所需的所有功能。 通过此接口，用户可以使用 lc-editor-design 提供的预制组件创建自定义弹窗。

## 示例 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialoginterface.html#%E7%A4%BA%E4%BE%8B)

typescript

```
const { Components, WorkerPortal, VirtualRender } = await eda.sys_Dialog.createReactComponentizationDialogInterface(
  {
    createContext: React.createContext,
    useContext: React.useContext,
    useRef: React.useRef,
    useEffect: React.useEffect,
    createElement: React.createElement,
  },
  {
    default: Reconciler,
    constants: {
      ContinuousEventPriority,
      DiscreteEventPriority,
      DefaultEventPriority,
      ConcurrentRoot,
    },
  },
);

const portal = new WorkerPortal();
const root = new VirtualRender();

function MyDialog() {
  return (
    <Modal defaultTop={100} defaultLeft={100} defaultWidth={800} defaultHeight={600}>
      <Dialog title="My Dialog">
        <Input placeholder="Enter text" />
      </Dialog>
    </Modal>
  );
}

root.render(
  <portal.Provider>
    <MyDialog />
  </portal.Provider>,
);
```

## 属性 [](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialoginterface.html#%E5%B1%9E%E6%80%A7)

|属性名|修饰符|类型|描述|
|---|---|---|---|
|[Components](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialoginterface.components.html)|[LC\_DESIGN\_COMPONENTS](https://prodocs.lceda.cn/cn/api/reference/pro-api.lc_design_components.html)|**_(ALPHA)_** 预制组件|
|[LC\_DESIGN\_COMPONENTS\_NAMES](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialoginterface.lc_design_components_names.html)|typeof [LC\_DESIGN\_COMPONENTS\_NAMES](https://prodocs.lceda.cn/cn/api/reference/pro-api.lc_design_components_names.html)|**_(ALPHA)_** 组件名称常量|
|[VirtualRender](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialoginterface.virtualrender.html)|new () => [ISYS\_ReactComponentizationDialogVirtualRender](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialogvirtualrender.html)|**_(ALPHA)_** VirtualRender 类|
|[WorkerPortal](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialoginterface.workerportal.html)|new () => [ISYS\_ReactComponentizationDialogWorkerPortal](https://prodocs.lceda.cn/cn/api/reference/pro-api.isys_reactcomponentizationdialogworkerportal.html)|**_(ALPHA)_** WorkerPortal 类|
