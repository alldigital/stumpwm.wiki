# Intro #

A lot of people ask about a floating mode for StumpWM to handle programs like
The Gimp that spawn many small windows and thus are (seemingly) difficult to
handle in a tiling window manager. Some people even run a nested X server with a
floating wm just for this case.

My (jli's) setup for the Gimp is a "gimp" StumpWM command which creates a new
Group named "gimp", loads a saved layout for the group, loads saved window
placement rules, and starts the Gimp, with all the windows going to their
predefined places. I find it works quite well, and it should extend to cover
other programs as well. If you have any comments, suggestions, etc., please poke
me in #stumpwm!

# Step-by-step instructions #

## Define a layout ##

My layout looks like this:
```
    ------------
   |0  |2       |
   |   |        |
   |---|        |
   |1  |        |
   |   |        |
    ------------
```
The little windows fit in frames 0 and 1 and the main image windows (and
everything else) go in frame 2. Save this layout to a file with the dump-group
command.

My file for a 1024x768 screen is:

    #S(STUMPWM::GDUMP :NUMBER 2. :NAME "gimp"
       :TREE
       (((#S(STUMPWM::FDUMP :NUMBER 0. :X 0. :Y 0. :WIDTH 265.
             :HEIGHT 384. :WINDOWS nil :CURRENT nil)
          #S(STUMPWM::FDUMP :NUMBER 1. :X 0. :Y 384. :WIDTH 265.
             :HEIGHT 384. :WINDOWS nil :CURRENT nil))
         #S(STUMPWM::FDUMP :NUMBER 2. :X 265. :Y 0. :WIDTH 759.
            :HEIGHT 768. :WINDOWS nil
            :CURRENT nil)))
       :CURRENT 1.)



## Define window placement rules ##

Start the Gimp and place the windows in the frames you want them to go. Now
define rules for each of the windows with the remember command (answer yes for
locking to the group[1] and no for using the title). Dump the rules to a file
with dump-rules. The rules created by "remember" aren't perfect, so you'll need
to tweak them a bit.

Mine is this:

    ((#1="gimp" 0. t t :CLASS "Gimp" :INSTANCE "gimp" :ROLE "gimp-toolbox")
     (#1# 1. t t :CLASS "Gimp" :INSTANCE "gimp" :ROLE "gimp-dock")
     (#1# 2. t t :CLASS "Gimp" :INSTANCE "gimp"))


I manually placed that last rule at the end. Any windows that are part of the
Gimp (except for the two default windows) will open in the biggest "main" frame
of the group.

[1] Locking to the group just means that StumpWM will try to place the window in
A Group with the same name as the group in which you originally defined the
rule.

## Define the gimp command ##

Here's what I have in my ~/.stumpwmrc. This macro defines a StumpWM command for
Creating a new group, loading the layout, loading the rules, and starting the
program.

    ;; courtesy of Peter Seibel
    (defmacro with-gensyms ((&rest names) &body body)
      `(let ,(loop for n in names collect `(,n (gensym)))
         ,@body))

    (defmacro program-with-layout (name &key (command (string-downcase (string name)))
                                   (props `'(:class ,(string-capitalize command))))
      (with-gensyms (s w h files-path layout rules)
        `(defcommand ,name () ()
           (let* ((,s (current-screen))
                  (,w (prin1-to-string (screen-width ,s)))
                  (,h (prin1-to-string (screen-height ,s)))
                  (,files-path "/home/jli/etc/stumpwm_files/")
                  (,layout (concat ,files-path ,command "-layout-" ,w "x" ,h))
                  (,rules (concat ,files-path ,command "-rules")))
             (gnew ,command)
             (restore-from-file ,layout)
             (restore-window-placement-rules ,rules)
             (run-or-raise ,command ,props)
             (place-existing-windows))))) ; needed if command was already run

    (program-with-layout gimp)

I keep my layout and rules in ~/etc/stumpwm_files/. The rules file is named
"gimp-rules" and the layout is named depending on screen resolution (e.g.,
"gimp-layout-1024x768"). The layout loaded will depend on your screen's
resolution when you call the newly-defined gimp command.

You can call the command like any other regular StumpWM command. Use <kbd>C-t ;
Gimp</kbd> or bind it to a key with `(define-key *root-map* (kbd "G") "gimp")`.

If you only use StumpWM on a single computer, or if all the screens you use have
The Same resolution, here's a simpler version of the above macro that doesn't
use gensyms or the `with-gensyms` macro.

    (defmacro program-with-layout (name &key (command (string-downcase (string name)))
                                   (props `'(:class ,(string-capitalize command))))
      `(defcommand ,name () ()
         (gnew ,command)
         (restore-from-file ,(concat "/home/you/etc/stumpwm_files/"
                                     command "-layout"))
         (restore-window-placement-rules ,(concat "/home/you/etc/stumpwm_files/"
                                                  command "-rules"))
         (run-or-raise ,command ,props)
         (place-existing-windows))) ; needed if the command has already been run


# Conclusion #

More work initially than just using a floating wm, and you have to define
layouts for different resolutions, but less work than adding a floating layer to
StumpWM :). Hope it helps.
