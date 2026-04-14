## 文件位置：`jsonnet/Settings.libsonnet`
可以通过本皮肤工具栏第一个按键打开“浮动面板”，然后在浮动面板中点按“微调”直达 `jsonnet/Settings.libsonnet` 文件

这是**普通用户唯一需要直接编辑的配置文件**。打开[文件](https://github.com/luozikuan/kongshan-suying/blob/main/jsonnet/Settings.libsonnet)根据注释修改配置项即可。

## 注意事项
工具栏滑动区域有两个选项：26-左移  27-右移

它们可以放到以下数组中：`toolbarSlideButtons: [ 26, 17, 1, 2, 3, 12, 10, 14 ],`

你在按住这两个按键时，可能会预期它们会持续地移动光标，但是由于滑动区域中的按键不支持 `repeatAction`，所以“按住时持续移动”这个功能只能在不开启滑动区域时才会生效。

要想让工具栏中部不可滑动，需要配置 toolbarSlideButtons 中的按键数量小于 toolbarSlideButtonsMaxCount。例如
```
  toolbarSlideButtons: [ 26, 17, 2, 3, 27 ], # 5个或更少

  # 滑动按钮区域占几个按键宽度
  toolbarSlideButtonsMaxCount: {
    portrait: 5,   # 竖屏
    landscape: 8,  # 横屏
  },
```
当然，也可以调大 toolbarSlideButtonsMaxCount 中的值。