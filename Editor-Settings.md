## Emacs

If you are Emacs user on MacOSX:

```elisp
;;
;; Restart dev server and reload browser
;;
(defun restart-dev-server-and-reload-browser ()
  (interactive)
  (let ((pidfile "/tmp/dev_server.pid")
        (browser "Google Chrome"))
    (if (not (file-exists-p pidfile))
        (message "Warning: dev server seems not running.")
      (shell-command (format "kill -QUIT `cat %s`" pidfile))
      (do-applescript (format "tell application \"%s\"
                                activate
                               end tell" browser)))))

(global-set-key "\C-x\C-j" 'restart-dev-server-and-reload-browser)
;(global-set-key [?\C-;] 'restart-dev-server-and-reload-browser)
```

## Vim

(TODO)


## Atom

(TODO)


## VisualStudioCode

(TODO)


## RubyMine

(TODO)


## PyCharm

(TODO)
