When modifying StumpWM is likely to crash StumwpWM or when debugging a reproducible crash bug it is best to use start an Xserver inside of the current one, using Xephyr.

To do so, first open Xephyr (` Xephyr -screen 1024x768 -br :1`), and then from a slime session run `(stumpwm:stumpwm ":1")`