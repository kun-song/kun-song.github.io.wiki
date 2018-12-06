```
;; 宋坤的配置
(package-initialize)

(global-linum-mode t)
(tool-bar-mode -1)
(scroll-bar-mode -1)
(global-company-mode t)

;; 光标
(setq-default cursor-type 'bar)

;; 禁止备份文件（xx~），备份文件不利于版本管理
(setq make-backup-files nil)

;; 

(defun open-init-file()
  (interactive)
  (find-file "~/.emacs.d/init.el"))

(global-set-key (kbd "<f1>") 'open-init-file)
```