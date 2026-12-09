# 自定义指南

本系列文档面向希望自行修改皮肤的普通用户。你不需要了解 Jsonnet 的全部语法，只需按照各篇说明找到对应文件和位置修改即可。

---

## 文件结构速览

```
jsonnet/
├── Settings.libsonnet      ← 日常设置入口
├── Buttons/                ← 各布局按键定义
├── Components/             ← 键盘组件（布局逻辑）
├── Constants/
│   ├── Colors.libsonnet    ← 所有颜色
│   └── Fonts.libsonnet     ← 所有字号
└── Styles/
    ├── BasicStyle.libsonnet ← 样式引擎（不建议轻易修改）
    └── KeyboardLayout.libsonnet ← 布局引擎（不建议轻易修改）
```

## 构建

修改后需要重新构建才能生效。

**电脑：**
```sh
jsonnet -S -m . ./jsonnet/main.jsonnet
```

**iPhone / iPad：** 在元书中长按皮肤 → 「运行 main.jsonnet」
