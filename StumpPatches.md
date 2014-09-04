Here are some patches users have created.

## No pop-ups ##

Some applications can take a few seconds to load and then pop up suddenly while you are typing away. However dialog boxes in the current application should appear. Put this code in your stumpwmrc to fix things.

For current CVS 2007 May.

```cl
    (defun window-should-seize-focus (window)
      (equalp (xlib:get-wm-class (window-xwin window)) "urxvt"))

    (defun window-in-current-wmgroup (window)
      (equalp (window-wmgroup window)
          (window-wmgroup (frame-window (window-frame window)))))

    (defun window-wmgroup (window)
      (or (ignore-errors (xlib:wm-hints-window-group (xlib:wm-hints (window-xwin window))))
          (gensym)))

    (defgeneric deny-window-request (window deny-list))

    (defun deny-request-p (window deny-list)
      (deny-window-request window deny-list))

    (defmethod deny-window-request (window (deny-list (eql t)))
      t)

    (defmethod deny-window-request (window (deny-list sequence))
      (find-if 'deny-window-request deny-list))

    (defmethod deny-window-request (window deny-list)
      (match-res-or-type window deny-list))

    (defmethod deny-window-request (window (deny-list function))
      (funcall deny-list window))


    (setf *deny-raise-request* nil)
    (setf *deny-map-request*
          (lambda(window) (not
                   (or (window-in-current-wmgroup window)
                   (window-should-seize-focus window)))))

    (setf *deny-raise-request* *deny-map-request*)
```

For the 2006 Debian package

```cl
    (defun window-should-seize-focus (window screen)
      (declare (ignore screen))
      (equalp (xlib:get-wm-class window) "urxvt"))

    (defun window-group (window)
      (or (ignore-errors (xlib:wm-hints-window-group (xlib:wm-hints window)))
          (gensym)))

    (defun window-parent (window)
      (multiple-value-bind (children parent) (xlib:query-tree window)
        (declare (ignore children))
        parent))

    (define-stump-event-handler :map-request (#|parent|# send-event-p window)
      (unless send-event-p
        (let* ((screen (window-screen window))
           (current-window-groupp
           (equalp (window-group window) (window-group (screen-current-window screen)))))
          ;; only absorb it if it's not already managed (it could be iconic)
          (unless (find window (screen-mapped-windows screen) :test 'xlib:window-equal)
        (process-new-window window)
        (absorb-mapped-window screen window))
          ;; Only give the window focus if it is in the current window group, or is somehow expected
          (if (or current-window-groupp
              (window-should-seize-focus window screen))
          (frame-raise-window screen (window-frame screen window) window)
          (hide-window window)))))
```

John Fremlin (john at fremlin.org)


## Reload everything including stumpwmrc ##

The normal reload does not reload the stumpwmrc for some reason. This fixes it

For CVS 2007 May

```cl
    (define-stumpwm-command "reload-all" ()
        (run-commands
         "reload"
         "loadrc"))
```

For the 2006 Debian package

```cl
    (define-stumpwm-command "reload" (screen)
      (echo-string screen "Reloading StumpWM...")
      (asdf:operate 'asdf:load-op :stumpwm)
      (multiple-value-bind (success err rc) (load-rc-file)
        (echo-string screen
             (if success
                 "Reloading StumpWM...Done"
                 (format nil "Error loading ~A: ~A" rc err)))))
```

John Fremlin (john at fremlin.org)

