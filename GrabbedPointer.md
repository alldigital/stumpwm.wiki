If you don't like the default "white square" cursor that appears after a
part of key sequence is pressed, you can change it by modifying
`*grab-pointer-...*` variables (except `*grab-pointer-count*` – it is an
internal variable).

Foreground and background colors should be represented by CLX color
objects and can be changed in several ways, for example (assuming that
you are in `:stumpwm` package):

```lisp
(setf *grab-pointer-foreground* (xlib:make-color :red 0.1 :green 0.25 :blue 0.5))
(setf *grab-pointer-background* (lookup-color (current-screen) "DeepSkyBlue"))
```

The default symbol of the cursor is a character 64 from the `cursor`
font, its mask is the character 65.  You can explore the characters with
`xfd` utility (`xfd -fn cursor`).  Play with the character and the mask
and don't forget to try the following:

```lisp
(setf *grab-pointer-character* 88)
(setf *grab-pointer-character-mask* 88)
```

You can also try to use a character from another suitable font, for
example:

```lisp
(setf *grab-pointer-font* "fixed")
```
