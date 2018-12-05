```
(package-initialize)

(global-linum-mode t)
(tool-bar-mode -1)
(scroll-bar-mode -1)
(global-company-mode t)

(setq cursor-type 'bar)

(defun open-init-file()
  (interactive)
  (find-file "~/.emacs.d/init.el"))

(global-set-key (kbd "<f1>") 'open-init-file)
```

教程 `C-h t`

退出 `C-x C-c`

开启行号 `M-x linum-mode`

关闭工具栏 `M-x tool-bar-mode`，或者在 .emacs.d/init.el 文件中添加：

```
(tool-bar-mode -1)
```

添加完后立即生效。


## emacs 基本用法

光标移动：

* 向上一行：`C-p`
* 向下一行：`C-n`
* 向左一个字符：`C-f`
* 向右一个字符：`C-b`
* 向下一页：`C-x ]`
* 向上一页：`C-x [`
* 行首：`C-a`
* 行尾：`C-e`

http://mmmyddd.github.io/wiki/emacs/moving-cursor.html

打开（新建）文件：`C-x C-f`
保存文件：`C-x C-s`
另存为：`C-x C-w`

窗口切换：`C-x o`

## Haskell 模式

`C-c C-z` 打开 Haskell REPL
`C-c C-l` 加载文件内容到 REPL