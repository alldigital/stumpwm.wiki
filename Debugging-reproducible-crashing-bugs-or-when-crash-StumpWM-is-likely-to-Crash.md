When modifying StumpWM is likely to crash StumwpWM or when debugging a reproducible crash bug it is best to use start an Xserver inside of the current one, using Xephyr.

Prerequisites:

1. Xephyr (`apt-get install xserver-xephyr`)
1. Stumpwm sources (`git clone https://github.com/stumpwm/stumpwm.git`)
1. Slime and Emacs (instructions here: https://github.com/slime/slime)

To do so:

Set your preferred lisp flavor with:
 ```lisp 
 (setq inferior-lisp-program "/opt/sbcl/bin/sbcl")
 ```
in a terminal launch a nested X11 session with Xephyr
 ```sh
 Xephyr -screen 1024x768 -br :1
 ```
Launch slime from emacs with "M-x slime"

Once it initializes, load stumpwm:
 ```lisp
 (asdf:load-system :stumpwm)
 ```
Launch stumpwm with (note that ":1" from Xephyr is the display we're launching stumpwm on as well)
 ```lisp
 (stumpwm:stumpwm ":1")
 ```
Finally, trigger the crash and export stack trace or fix the problem!