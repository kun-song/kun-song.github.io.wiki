```
; 宋坤的配置

;; 包管理器
(require 'package)
(package-initialize)
(setq package-archives '(("gnu" . "http://elpa.gnu.org/packages/")
                         ("org" . "http://orgmode.org/elpa/")
                         ("melpa" . "http://melpa.org/packages/")
                         ("melpa-stable" . "http://stable.melpa.org/packages/"))
 package-archive-priorities '(("melpa-stable" . 1)))

;; cl - Common Lisp Extension
(require 'cl)

;; 添加包
(defvar my/packages '(
                company
                hungry-delete
                swiper
                counsel
                smartparens
                exec-path-from-shell
                spacemacs-theme
		        solarized-theme
                ) "Default packages")

(setq package-selected-packages my/packages)


(defun my/packages-installed-p ()
     (loop for pkg in my/packages
           when (not (package-installed-p pkg)) do (return nil)
           finally (return t)))

(unless (my/packages-installed-p)
     (message "%s" "Refreshing package database...")
     (package-refresh-contents)
     (dolist (pkg my/packages)
       (when (not (package-installed-p pkg))
         (package-install pkg))))

;; Find Executable Path on OS X
(when (memq window-system '(mac ns))
  (exec-path-from-shell-initialize))

;; swiper 配置
(ivy-mode 1)
(setq ivy-use-virtual-buffers t)
(setq enable-recursive-minibuffers t)
(global-set-key "\C-s" 'swiper)
(global-set-key (kbd "C-c C-r") 'ivy-resume)
(global-set-key (kbd "<f6>") 'ivy-resume)
(global-set-key (kbd "M-x") 'counsel-M-x)
(global-set-key (kbd "C-x C-f") 'counsel-find-file)
(global-set-key (kbd "C-h f") 'counsel-describe-function)
(global-set-key (kbd "C-h v") 'counsel-describe-variable)
(global-set-key (kbd "C-h l") 'counsel-find-library)
(global-set-key (kbd "<f2> i") 'counsel-info-lookup-symbol)
(global-set-key (kbd "<f2> u") 'counsel-unicode-char)
(global-set-key (kbd "C-c g") 'counsel-git)
(global-set-key (kbd "C-c j") 'counsel-git-grep)
(global-set-key (kbd "C-c k") 'counsel-ag)
(global-set-key (kbd "C-x l") 'counsel-locate)
(global-set-key (kbd "C-S-o") 'counsel-rhythmbox)
(define-key minibuffer-local-map (kbd "C-r") 'counsel-minibuffer-history)

;; 启动加载主题
(add-to-list 'my/packages 'spacemacs-theme)
(load-theme 'spacemacs-dark t)

;; 括号补全
(require 'smartparens-config)
(smartparens-global-mode t)

;; 关闭默认启动提示
(setq inhibit-startup-screen t)

;; 启动全屏
(setq initial-frame-alist (quote ((fullscreen . maximized))))

;; 显式行号
(global-linum-mode t)

;; 显式列号
(column-number-mode t)

;; 去掉工具栏
(tool-bar-mode -1)

;; 去掉侧滑栏
(scroll-bar-mode -1)

;; 全局自动补全
(global-company-mode t)

;; 更改显示字体大小 16pt
;; http://stackoverflow.com/questions/294664/how-to-set-the-font-size-in-emacs
(set-face-attribute 'default nil :height 160)

;; 光标
(setq-default cursor-type 'bar)

;; 禁止备份文件（xx~），备份文件不利于版本管理
(setq make-backup-files nil)

;; 文档语法高亮
(require 'org)
(setq org-src-fontify-natively t)

;; 自动匹配括号
(add-hook 'emacs-lisp-mode-hook 'show-paren-mode)

;; 高亮当前行
(global-hl-line-mode 1)

;; 最近打开文件
(require 'recentf)
(recentf-mode 1)  ;; 1 == t
(setq recentf-max-menu-items 25)

;;(global-set-key "\C-x\ \C-r" 'recentf-open-files)

;; F1 打开 init.el 配置文件
(defun open-init-file()
  (interactive)
  (find-file "~/.emacs.d/init.el"))
(global-set-key (kbd "<f1>") 'open-init-file)

;; 选中编辑删除
(delete-selection-mode t)

;; 源码查找函数，绑定到快捷键，通过 counsel 实现，此处注释掉
;;(global-set-key (kbd "C-c C-f") 'find-function)
;;(global-set-key (kbd "C-c C-v") 'find-variable)
;;(global-set-key (kbd "C-c C-k") 'find-function-on-key)
```