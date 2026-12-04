DSL: Domain-Specific Language（领域专用语言）

本文是按键参数的完整语法参考。基础用法（修改动作、文字、图标）见[修改按键功能](修改按键功能)。

---

本文介绍「空山素影」在 `jsonnet/Buttons/` 中使用的按键配置。新版本使用元书 Schema v2 的状态语法，同时保留皮肤自己的文字、图标、滑动和长按简写。修改 `*.libsonnet` 后，在元书的皮肤开发者模式中长按皮肤，选择「运行 main.jsonnet」。基础操作见[修改按键功能](修改按键功能)。

> 本文适用于支持 Schema v2 状态语法的元书版本。目前 Android 版尚不支持本次更新使用的新状态语法。

## 按键结构与上下滑

`name` 是按键的标识，`params` 定义点击动作、显示内容、手势和状态。修改已有按键时，通常只需改它的 `params`。

```jsonnet
aButton: {
  name: 'aButton',
  params: {
    action: { character: 'a' },
    swipeUp: { action: { character: '!' } },
    swipeDown: { action: { shortcut: '#selectText' }, text: '全' },
  },
},
```

`character` 和 `symbol` 动作可以推导显示文字。需要单独指定显示内容时，使用 `text`、`systemImageName` 或 `assetImageName`。`systemImageName` 也可以写成 `{ ios: 'shift', android: 'shift' }` 来分别指定两端的图标。滑动提示的显示受按键样式和皮肤设置控制。

## `uppercased`、`capsLocked` 与 `preediting`

- `uppercased` 在 Shift 激活时生效，包括按住 Shift 和大写锁定。
- `capsLocked` 只在大写锁定时生效，覆盖 `uppercased` 已设置的字段。
- `preediting` 在 Rime 有未上屏编码时生效。当前按键有 `preediting` 覆盖时，输入中优先应用它，暂时跳过该键的大小写覆盖。

例如，让 Shift 在输入中变成分词键：

```jsonnet
shiftButton: {
  name: 'shiftButton',
  params: {
    action: 'shift',
    systemImageName: 'shift',
    uppercased: { systemImageName: 'shift.fill' },
    capsLocked: { systemImageName: 'capslock.fill' },
    preediting: {
      action: { character: "'" },
      text: '分词',
    },
  },
},
```

状态块只需填写发生变化的项。可以用 `swipeUp`、`swipeDown` 等简写，也可以直接填写 `swipeUpAction`、`swipeDownAction`、`foregroundStyle` 等元书原生字段。两种写法同时设置同一个字段时，原生字段优先。例如 `swipeDownAction: null` 会清除继承来的下滑动作。

空格键在未输入编码时可以显示当前方案名。进入 `preediting` 后，独立的方案名图层会隐藏，点击仍执行 `space`。普通拼音布局的空格此时显示「选定」，上滑可以让次选上屏。

## `states` 与 `when` 条件

`states` 是按顺序检查的规则列表，每项都要有 `when`。同一个 `when` 中的条件必须全部满足。多条规则同时匹配时，后面的规则覆盖同名字段。规则内可以直接写 `text`、`systemImageName`、`swipeUp`、`swipeDown`、`action` 和 `style`，也可以嵌套 `uppercased`、`capsLocked` 或 `preediting`。

下面让逗号键在 Rime 英文模式下改为点击句号、上滑逗号：

```jsonnet
params: {
  action: { character: ',' },
  text: '，',
  swipeUp: { action: { character: '.' }, text: '。' },
  states: [
    {
      when: { rimeOption: { name: 'ascii_mode', value: true } },
      action: { character: '.' },
      text: '.',
      swipeUp: { action: { character: ',' }, text: ',' },
    },
  ],
},
```

`states` 先应用，随后元书根据当前状态应用 `preediting` 或大小写覆盖。若多条规则都生成了 `foregroundStyle`，后匹配项会替换整个前景列表。需要同时改变主文字和滑动提示时，可把它们写在同一条规则中。

| 条件 | `when` 示例 |
| --- | --- |
| Rime 开关 | `{ rimeOption: { name: 'ascii_mode', value: true } }` |
| 当前输入方案 | `{ rimeSchema: 'double_pinyin_flypy' }`，也可用 `rimeSchemaName` 按名称匹配 |
| 宿主回车键类型 | `{ returnKeyType: [6, 7] }`，分别匹配搜索和发送 |
| 回车是否可用 | `{ returnKeyEnabled: false }` |
| 输入框是否有内容 | `{ hasText: false }` |
| 符号或 Emoji 键盘锁定 | `{ symbolicKeyboardLocked: true }` 或 `{ emojiKeyboardLocked: true }` |
| 最近一次按键动作 | `{ lastAction: { shortcut: '#selectText' } }` |
| 皮肤自定义状态 | `{ skinState: { key: 'showAux', value: true } }` |

`when` 会按原样传给元书。比如要匹配 `lastAction`，就填元书实际收到的动作。英文独立键盘会把普通按键的 `character` 动作转成 `symbol`，这一转换不会修改 `when`。

以下示例可放在已有功能键的 `params` 中。点一次执行全选，再点同一键执行剪切；下一次动作发生后会重新判断条件。

```jsonnet
params: {
  action: { shortcut: '#selectText' },
  text: '全选',
  states: [
    {
      when: { lastAction: { shortcut: '#selectText' } },
      action: { shortcut: '#cut' },
      text: '剪切',
    },
  ],
},
```

如果希望切换后持续保持，使用 `setSkinState` 或 `toggleSkinState` 更新状态，再用 `when.skinState` 匹配。完整条件与叠加规则见[元书状态文档](https://ihsiao.com/apps/hamster/v3/docs/guides/skins/v2/states/)。

## `OnAlphabetic` 英文布局覆盖

`OnAlphabetic` 用于生成英文独立布局时修改按键。它适用于英文 26 键，以及从英文键盘进入的行式数字、行式符号布局。Rime 的 `ascii_mode` 是运行中的输入状态，使用 `states[].when.rimeOption` 配置。

例如，在已有逗号键的 `params` 中加上：

```jsonnet
OnAlphabetic: {
  text: ',',
  swipeUp: { text: '.' },
},
```

## `longPress` 与 `longPressGrid`

`longPress` 是单行长按菜单。每项填写 `action`，也可以加上文字或图标。用 `selected: true` 指定初始选中项。省略时选中中间项，偶数项时选中间靠右的一项。

```jsonnet
longPress: [
  { action: { character: 'p' } },
  { action: { character: '0' } },
  { action: { character: 'P' }, selected: true },
],
```

`longPressGrid.rows` 按行填写格子。可选格子必须有 `action`，空格子写 `null` 或字符串 `'~'`，各行长度可以不同。`anchor` 和 `selected` 使用从 `0` 开始的行列坐标。前者指定与按键对齐的格子，后者指定打开时高亮的格子。

```jsonnet
longPressGrid: {
  rows: [
    [null, { action: { sendKeys: 'up' }, text: '↑' }, null],
    [{ action: { sendKeys: 'left' }, text: '←' }, null, { action: { sendKeys: 'right' }, text: '→' }],
    [null, { action: { sendKeys: 'down' }, text: '↓' }, null],
  ],
  anchor: { row: 1, col: 1 },
  selected: { row: 0, col: 1 },
},
```

同一个键可以同时配置两种菜单。支持网格的元书优先使用有效网格。面板尺寸、间距和位置的配置见[元书长按符号网格文档](https://ihsiao.com/apps/hamster/v3/docs/guides/skins/hintsymbolsgrid/)。

## 单键样式

按键级 `style` 与 `name`、`params` 同级，状态专用的 `style` 写在对应的 `params` 状态块内。覆盖顺序为布局样式 → 按键样式 → 当前状态块样式。`foreground`、`background`、`swipeUp` 和 `swipeDown` 样式可以写成对象，也可以写成返回样式对象的 `function(p)`。函数可用 `p.isDark` 区分深浅色。

例如，在已有按键的 `params` 中加入以下状态，让中文逗号键在有未上屏编码时只改变背景色：

```jsonnet
preediting: {
  style: {
    background: { normalColor: '#FF9900' },
  },
},
```

编辑已有状态时可用 Jsonnet 的 `+:` 保留其中其他字段，例如 `preediting+: { text: '确认' }`。

## 从旧版配置迁移

| 旧字段 | 新写法 |
| --- | --- |
| `whenPreeditChanged` | `preediting` |
| `whenKeyboardAction` | `states` 中的 `when.lastAction` |
| `lockedNotificationMatchState: true` | 用动作更新皮肤状态，再用 `when.skinState` 匹配 |
| `whenRimeOptionChanged` | `states` 中的 `when.rimeOption` |
| `whenRimeSchemaChanged` | `states` 中的 `when.rimeSchema` 或 `when.rimeSchemaName` |
| `whenReturnKeyChanged` | 确实需要更改按键时用 `when.returnKeyType`。仅用于刷新 `$returnKeyType` 的配置可以删除 |

`$rimeSchemaName` 和 `$returnKeyType` 由元书自动刷新。迁移手写 YAML 时，可进一步参阅[元书 Schema v2 迁移指南](https://ihsiao.com/apps/hamster/v3/docs/guides/skins/v2/migration/)。