DSL: Domain-Specific Language（领域专用语言）

本文是按键参数的完整语法参考。基础用法（修改动作、文字、图标）见[修改按键功能](修改按键功能)。

---

## uppercased / capsLocked — Shift 和大写锁定状态

`uppercased` 在按下 Shift 后生效，`capsLocked` 在大写锁定后生效。两者都可以覆盖 params 中的 `action`、`text`、`systemImageName`：

```jsonnet
shiftButton: {
  name: 'shiftButton',
  params: {
    action: 'shift',
    systemImageName: 'shift',
    uppercased:  { systemImageName: 'shift.fill' },
    capsLocked:  { systemImageName: 'capslock.fill' },
  },
},
```

---

## longPress — 长按菜单

`longPress` 是一个数组，每项是一个可点击的菜单选项。  
用 `selected: true` 标记初始选中项；不指定时默认选中中间项（偶数个时选中间偏右）。

```jsonnet
pButton: {
  name: 'pButton',
  params: {
    action: { character: 'p' },
    longPress: [
      { action: { character: 'p' } },
      { action: { character: '0' } },
      { action: { character: 'P' }, selected: true },
    ],
  },
},
```

---

## OnAlphabetic — 英文键盘状态覆盖

切换到英文键盘时，用 `OnAlphabetic` 覆盖显示和动作。

**仅在以下两种场景有效：**
1. 26 键布局的按键（`Layout26.libsonnet` 和 `Common.libsonnet`）
2. 行式数字键盘（`numericLayout: 'row'`）的按键（`LayoutNumeric.libsonnet`）

```jsonnet
commaButton: {
  name: 'commaButton',
  params: {
    action: { character: ',' },
    text: '，',                           // 中文键盘显示
    swipeUp: { action: { character: '.' }, text: '。' },

    OnAlphabetic: {
      text: ',',                          // 英文键盘显示
      swipeUp: { text: '.' },
    },
  },
},
```

---

## whenPreeditChanged — 预编辑状态覆盖

有未上屏拼音时，覆盖按键的显示和动作：

```jsonnet
numericButton: {
  name: 'numericButton',
  params: {
    action: { keyboardType: 'numeric' },
    text: '123',

    whenPreeditChanged: {
      action: { character: "'" },  // 预编辑时变为分词键
      text: '分词',
    },
  },
},
```

---

## whenKeyboardAction — 监听键盘动作后切换状态

监听到某个动作执行后，让按键临时切换为另一个功能。例如执行"全选"后，按键自动变成"剪切"：

```jsonnet
functionButton: {
  name: 'functionButton',
  params: {
    action: { shortcut: '#selectText' },
    systemImageName: 'selection.pin.in.out',

    whenKeyboardAction: [
      {
        notificationKeyboardAction: { shortcut: '#selectText' },
        action: { shortcut: '#cut' },
        systemImageName: 'scissors',
        // 执行剪切后自动恢复回全选（默认行为）
      },
    ],
  },
},
```

添加 `lockedNotificationMatchState: true` 可以让切换后的状态持续保持，不自动恢复：

```jsonnet
lockedNotificationMatchState: true,
```

---

## whenRimeOptionChanged — 响应 Rime 选项变化

当某个 Rime 选项（如 `ascii_mode`）开启或关闭时，更新按键的显示或动作。

- `optionName`：Rime 选项名
- `optionValue`：触发变化的目标值，**必须是布尔值**（`true` / `false`），不能写字符串

默认状态的配置写在 `params` 中，变化后的配置写在 `whenRimeOptionChanged` 中：

```jsonnet
bButton: {
  name: 'bButton',
  params: {
    action: { character: 'b' },
    text: 'B',                            // 中文模式（ascii_mode=false）显示大写

    whenRimeOptionChanged: {
      optionName: 'ascii_mode',
      optionValue: true,
      text: 'b',                          // 英文模式（ascii_mode=true）显示小写
    },
  },
},
```

`whenRimeOptionChanged` 也可以覆盖 `action`、`swipeUp`、`swipeDown` 等：

```jsonnet
whenRimeOptionChanged: {
  optionName: 'ascii_mode',
  optionValue: true,
  action: { character: '.' },
  swipeUp: { action: { character: ',' } },
},
```

---

## whenRimeSchemaChanged — 响应输入方案切换

切换到特定输入方案时，更新按键状态。可以提供 `rimeSchemaID` 或 `rimeSchemaName` 来指定目标方案（推荐使用 `rimeSchemaID`）：

```jsonnet
whenRimeSchemaChanged: {
  rimeSchemaID: 'double_pinyin_flypy', // 当切换为这个方案时
  text: '小鹤',                        // 将 text 改为“小鹤”
},
```
