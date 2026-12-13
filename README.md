# flag-painter

用 Qt 画国旗的小应用：点一下按钮，画布上就画出对应的国旗。

## 内容

| 文件 | 作用 |
| --- | --- |
| `src/MainWindow.*` | 主窗口与五面国旗的绘制 |
| `src/CircleItem.h` | 圆形图元 |
| `src/RectItem.h` | 矩形图元 |
| `src/StarItem.h` | 五角星图元 |

## 构建

需要 Qt 与 xmake：

```
xmake
xmake run
```
