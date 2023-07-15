# 如何使用 lsp-bridge-peek？

![lsp-bridge-peek](https://github.com/AllTheLife/pictures/blob/main/2023-07-15_21-37.png)

## 基本用法
`lsp-bridge-peek` 的基本用法是在不离开当前缓冲区的情况下阅读符号的定义和引用。这在阅读和编写代码时经常非常有帮助。

在一个 symbol 上输入 `M-x lsp-bridge-peek`，可以查看其定义和引用。一个预览窗口将在当前行的下方下打开，并跟随光标移动。您可以使用以下按键在预览窗口中浏览：

- `M-n`、`M-p`：下一行/上一行。
- `M-N`、`M-P`：下一个/上一个定义或引用。
- `M-l j`：跳转到定义或引用。
- `M-l b`：返回到 lsp-bridge-peek-jump 之前的位置。
- `C-g`：关闭预览窗口。
这些按键是在 `lsp-bridge-peek-keymap` 中定义的，你可以自行设置。

## 更高级的用法：`lsp-bridge-peek-symbol-tree`
在阅读定义或引用时，我们经常发现它调用了另一个函数，并且我们也对该函数的定义和引用感兴趣。使用传统的代码阅读工具，我们很快就会在许多 buffer 中迷失方向。

在 lsp-bridge-peek 中这不是一个问题。在预览会话中，只需输入 `M-x lsp-bridge-peek-through`（你可以把它绑定到任何你喜欢的键），此时预览窗口中的每个 symbol 的开头将附加一个 ACE 字符串，然后您就知道该怎么做了 :) 只需键入它以查看该符号的定义和引用，内容仍然显示在刚刚那个预览窗口中。

多次执行此操作，你 peek 的历史记录将显示在预览窗口的底部，如下所示：

```
func1 -> func2 -> [func3]
```

您可以键入 `<left>` 和 `<right>` 在历史记录中移动。现在回到 `func2`，历史记录就变成了：

```
func1 -> [func2] -> func3
```

此时，您可以再次浏览 `func2 的定义和引用。

如果现在我们 peek through `func4`，历史记录将变为：

```
func1 -> func2 < [func4]
```

`<` 表示您在此处创建了一个分支。当前分支是 `func4`，而另一个分支是 `func3`。你可以通过键入 `<up>`/`<down>` 在分支之间切换。恭喜！您刚刚学会了一种浏览树状代码阅读历史的最有效方法。