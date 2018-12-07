```
(package-initialize)

(global-linum-mode t)
(tool-bar-mode -1)
(scroll-bar-mode -1)
(global-company-mode t)

;; 关闭默认启动提示
(setq inhibit-startup-screen t)

;; 光标
(setq-default cursor-type 'bar)

;; 禁止备份文件（xx~），备份文件不利于版本管理
(setq make-backup-files nil)

;; 文档语法高亮
(require 'org)
(setq org-src-fontify-natively t)

;; 最近打开文件
(require 'recentf)
(recentf-mode 1)  ;; 1 == t
(setq recentf-max-menu-items 25)
(global-set-key "\C-x\ \C-r" 'recentf-open-files)

;; F1 打开 init.el 配置文件
(defun open-init-file()
  (interactive)
  (find-file "~/.emacs.d/init.el"))

(global-set-key (kbd "<f1>") 'open-init-file)
```