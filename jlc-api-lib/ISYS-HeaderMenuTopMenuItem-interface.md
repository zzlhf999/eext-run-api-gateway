# ISYS_HeaderMenuTopMenuItem interface

顶部一级菜单项

## 签名

```typescript
interface ISYS_HeaderMenuTopMenuItem
```

## 属性

| 属性名 | 修饰符 | 类型 | 描述 |
|--------|--------|------|------|
| `id` | | `string` | 菜单项 ID，不可重复 |
| `menuItems?` | | `Array<ISYS_HeaderMenuSub1MenuItem \| null>` | （可选）子菜单项 |
| `registerFn?` | | `string` | （可选）注册方法名称（需要在扩展入口文件导出该方法） |
| `title` | | `string` | 菜单项标题 |