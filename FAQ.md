This is the stumpwm FAQ. If you have a FAQ but don't have the answer, put it up anyway and hopefully someone will answer it. Asking in the IRC channel (#stumpwm on freenode) may also yield good results!

How Do I build Stumpwm?
-----------------------

If you intend to use sbcl you need to install portable-clx.
If you're using clisp, make sure it has been compiled with mit-clx.
As of clisp 2.42, new-clx should be good enough to run stumpwm.

Building stumpwm from CVS requires that you build the configure script:

    $ autoconf

If there's already a configure script then just run it.

    $ ./configure

By default StumpWM elects sbcl. You can explicitly use clisp this way:

    $ ./configure --with-lisp=clisp

If your lisps are in strange places you may need to tell the script where to find them:

    $ ./configure --with-sbcl=/home/sabetts/opt/bin/sbcl --with-clisp=/usr/local/downstairs/to/the/left/clisp

Now build it:

    $ make

If all goes well, you should have a StumpWM binary now. Sorry there's
no install yet. Just copy the binary wherever you want or run it out
of the stumpwm/ directory.

How Do I change the prefix key?
-------------------------------

Changing the prefix key is done with set-prefix-key.

If you would like to change it to the very nice <kbd>C-z</kbd> try `(set-prefix-key (kbd "C-z"))`

You can also change it interactively with the escape command: <kbd>C-t ; escape C-z</kbd>

How do I use a key number as prefix key?
----------------------------------------
The short answer is that you don't. In stead, you use xmodmap to map the keycode to an unused key (for example F20). See next question for an example.

How Do I make my windows key the prefix key?
--------------------------------------------
As far as I (LqR) know, the left windows key has #115 and the right one is 117.
If it doesn't work for you, you might want to run xev to find the number of your
windows key.

First, you need to map your windows key to a X key, for example F20. Do `xmodmap
-e "keycode 115 = F20"`. If you are going to use this setup permanently, you
might want to add this mapping statically by adding a line with the above
mentioned command in your .xinitrc (before StumpWM!), or by adding `xmodmap
$HOME/.xmodmaprc` (also before stumpwm) to your .xinitrc and adding `keycode 115
= F20` and any other xmodmap commands you wish to your .xmodmaprc

Then, set StumpWM to use the "F20" key (== your left windows key) by adding
`(set-prefix-key (kbd "F20"))` to your .stumpwmrc. Also, remember to do
`(in-package :stumpwm)` in your rc file, or else StumpWM won't find the function
`kbd`! Alternatively you can use `stumpwm:kbd` instead of `kbd` and omit
`(in-package :stumpwm)`.

How do I make keybindings that don't use the prefix key?
--------------------------------------------------------
Use the `*top-map*` rather than the `*root-map*`. For example,

    (define-key *top-map* (kbd "M-1") "gselect 1")

Now, pressing Meta-1 (without the prefix key) will call "gselect 1".

Does StumpWM support having dual-head/multiple monitor setups?
--------------------------------------------------------------

    21:59 <male> Would somebody please put it in the FAQ.
    22:00 <male> StumpWM will only use Xinerama/Xrandr info that exists. You still have to set up X properly.
    22:00 <male> As with any other WM.
    22:00 <male> Xrandr is a 'superset' of Xinerama.
    22:00 <male> StumpWM supports Xrandr too.
    22:00 <male> But only if you set it up first! :-P
    22:01 <male> (but go to #xorg for that)

(from #stumpwm on freenode)


How do I make the caps lock key more useful?
--------------------------------------------
You can remap it to be another Ctrl key in a manner similar to the above.
Add

    remove lock = Caps_Lock
    add control = Caps_Lock

to your ~/.xmodmaprc

`man xmodmap` generally provides other interesting examples as well.

Does StumpWM have a manual?
---------------------------
Yes, the texinfo manual comes with StumpWM and is called stumpwm.texi. To build an info file out of it run:

    $ makeinfo stumpwm.texi


What lisps does StumpWM currently work on? Which one should I choose?
---------------------------------------------------------------------
Right now it runs on SBCL, CLISP, and (recently) OpenMCL. It probably runs on others, but they haven't been tested.

Some differences of stumpwm on SBCL and CLISP are:
* with SBCL, the binary is bigger (ex: 32 Mb), with CLISP smaller
* Some users have reported SBCL being sluggish when compiled with multithreading. Users have also reported that this was fixed with SBCL version 1.0.16.

See [[Compiling SBCL|CompilingSBCL]] and [[Compiling CLISP|CompilingCLISP]].

I'm coming from ratpoison and I want to convert my rc file to work with StumpWM. Where do I start?
--------------------------------------------------------------------------------------------------
Yeah, this is one of the reasons I'm too afraid to migrate any time soon.

I'm getting a gray or black border around some windows but not others. Why?
---------------------------------------------------------------------------

Some windows provide a resize increment hint that asks the window manager to ensure it's size is always a multiple of  these hints. For instance, Xterms have a resize increment hint based on the size of the font they use. This way they resize by columns and rows.

Why is the mouse pointer an X and how do I change it?
-----------------------------------------------------

That's the default pointer icon for X windows. To change it to an arrow:


    $ xsetroot -cursor_name left_ptr


Or put this in your rc file:

    (stumpwm:run-shell-command "xsetroot -cursor_name left_ptr")


Why is the stumpwm binary so big?
---------------------------------
When you build an image using sbcl, it's about 32M. For window managers that's
pretty big. The reason is because all of sbcl is dumped with stumpwm. Remember,
stumpwm runs on a full common lisp distribution which depending on who you ask
is jam packed with features and functionality or bloated. Dumping an image, as
stumpwm does, is the equivalent of statically linking all the dependency
libraries in a C program.

However, sbcl is not your only choice. clisp works well and is significantly
smaller.

How do I pull windows with numbers higher than 9?
-------------------------------------------------

Either do <kbd>C-t ; pull RET</kbd> and it will prompt you for a window number,
or bind just "pull" to a key and it will prompt you for a window number.

How do I make StumpWM recognize modifiers like ISO_Level3_Shift (aka AltGr)?
---------------------------------------------------------------------------
Although this does not fix the problem, this workaround in ~/.stumpwmrc works:

    (defparameter *shift-map* (make-sparse-keymap))
    (define-key *root-map* (kbd "ISO_Level3_Shift") '*shift-map*)

    ;; To map the help on C-t AltGr-q:

    (define-key *shift-map* (kbd "q") "help")


My system lags something horrible when I use StumpWM with SBCL
--------------------------------------------------------------
It would seem that SBCL threading in combination with StumpWM causes this. You
could switch to clisp or rebuild SBCL without thread support. Note that users
have reported SBCL version 1.0.16 fixed the multi-threading issues, so try a more
recent version!

Why don't the message windows disappear?
----------------------------------------
mit-clx, used with clisp, doesn't support timeouts. Use new-clx instead.
Alternatively, the problem can be worked around by periodically sending
meaningless X events, thereby breaking mit-clx's blocking read and returning
control to StumpWM (to do things like unmap those message windows.)

Put the following in your ~/.xinitrc file, before the call to StumpWM:


    (while sleep 1; do xprop -root -f FOO 8s -set FOO foo; done )&

This will give StumpWM timers a one-second resolution, which is sufficient
for clearing message windows and updating the mode-line.

Where can I get help from humans?
---------------------------------

StumpWM has a [mailing list](http://mail.nongnu.org/mailman/listinfo/stumpwm-devel) and an IRC
channel: #stumpwm on irc.freenode.net. Both are pretty helpful.

I'm using clisp. Why does my build fail with a message about cl-ppcre?
----------------------------------------------------------------------

You need cl-ppcre to build stumpwm. The stumpwm releases come with a copy but if
you're running stumpwm from git, you need to grab yourself one. Here are the
steps:

* download and unpack cl-ppcre somewhere nice. I'll assume you've unpacked it in ~/contrib/
* Now you can go to the stumpwm directory and run:

    $ ./configure --with-lisp=clisp --with-clisp=~/bin/clisp --with-ppcre=~/contrib/cl-ppcre-1.3.0 && make

Note that praying is no longer required.

Can I use a panel and still use the built in mode-line?
-------------------------------------------------------
For example have the mode-line at the top of the screen and have a panel
at the bottom for using applications like NetworkManager.

Can I use a panel other than the built in mode-line?
----------------------------------------------------
Yes, using StumpWM from the [[Git]] repository. KDE's kicker and Gnome's
gnome-panel work fine, as should any other panel application that remembers to
set its dock type *before* calling XMapWindow.

<http://standards.freedesktop.org/wm-spec/wm-spec-1.4.html>

### To use KDE's kicker

* see: [Make_xmonad_your_window_manager_in_KDE](http://www.haskell.org/haskellwiki/Xmonad/Using_xmonad_in_KDE#Make_xmonad_your_window_manager_in_KDE)

#### Notes for using the above link with stumpwm:

1. For stumpwm integration you will only have to disable KDE's control of the 
Desktops as described in the link.

2. Then create the set_window_manager.sh also described in the link. 
Hint: to get the location of your stumpwm you can execute the following in 
Emacs: With the point (your cursor) in front of the export KDEWM= `C-u M-! which stumpwm`

3. Logout of KDE and log back in. Upon logging in the Kicker will
startup before stumpwm is finished loading. Just wait a few seconds and
you will be greeted by the stumpwm welcome message. Stumpwm will now
use kicker as the mode-line; so as you create groups they will show up
in the pager(if you hover your cursor over the pager it will display
the name of the group) if you have it on. Applications will also
appear in the Task Manager if you have it on as well.  

**Note**: 
* If you want to make changes to any of the panels I found that it is easiest
to create a floating group for that. `gnew-float settings` 

* If you move the panel around I have noticed that it will cause things to freeze up
and glitch for a few seconds upto a minute after making the change but
after that everything goes back to normal.


 When compiling I am getting errors about "clx-system::SB-BSD-SOCKETS" missing
------------------------------------------------------------------------------
I am using SBCL, and I have previously been able to build StumpWM just fine from
GIT, only now I can't anymore, because make throws me "Error during processing
of --eval option (LOAD #P"./make-image.lisp"):

  component CLX-SYSTEM::SB-BSD-SOCKETS not found, required by
  #<SYSTEM "clx" {10025F7061}>".

I have both cl-clx-0.7.3 and cl-ppcre-1.2.16.

I use dwm/ion/wmii, why should I switch to Stumpwm?
---------------------------------------------------

Well, dwm requires you to edit the source code and recompile, then restart, to
configure it. Not really my idea of a good time. With StumpWM, you can edit your
~/.stumpwmrc and evaluate it right then and there with stumpwm-mode.el, send
commands from your shell of choice using the stumpish command, or press C-t : to
send lisp commands straight to the lisp running StumpWM. You can completely (or
slightly, if you prefer) alter its behavior ... while it's running.

***

I mentioned this question in #stumpwm, it seems someone has had this error about
a year ago, the cause being a broken SBCL from FreeBSD ports. And I'm not sure
but "CLX-SYSTEM::SB-BSD-SOCKETS" seems weird to me (it may not be). Also,
there's a mailing list you may wish to ask this question on if you still have a
problem here: http://lists.nongnu.org/mailman/listinfo/stumpwm-devel

> I'll toy around with SBCL a bit and see what I find. Thanks anyway.

 How do I close a window (read:the equivalent of pressing the x icon in a window manager with borders) in stump?
-----------------------------------------------------------------------------------------------------------------
<kbd>C-t k</kbd>

How do I make keypresses show up in a message window as I press them?
---------------------------------------------------------------------

Add the following code to your .stumpwmrc file (note: this will pause every command for 0.5 seconds, making your stumpwm slightly slower):

    ;; Code by Male
    ;; Display the keysequence in progress
    (defun key-press-hook (key key-seq cmd)
      (declare (ignore key))
      (unless (eq *top-map* *resize-map*)
        (let ((*message-window-gravity* :bottom-right))
          (message "Key sequence: ~A" (print-key-seq (reverse key-seq))))
        (when (stringp cmd)
          ;; Give 'em time to read it.
          (sleep 0.5))))

    (defmacro replace-hook (hook fn)
     `(remove-hook ,hook ,fn)
     `(add-hook ,hook ,fn))

    (replace-hook *key-press-hook* 'key-press-hook)

I'm trying to use sprev/snext in my xinerama setup to switch heads, but nothing happens
---------------------------------------------------------------------------------------
snext/sprev only work for non-xinerama multi-head set ups. When Xinerama is enabled a head is just a frame, so use the frame commands to switch heads.

I'm on gentoo and stumpwm fails to start. It produces the error: There is no applicable method for the generic function #<STANDARD-GENERIC-FUNCTION STUMPWM::SCREEN-MESSAGE-CC (1)> when called with arguments (NIL).
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

You're missing a font package that StumpWM needs to run.

StumpWM's default font, "9x15bold" is part of `media-fonts/font-misc-misc`. This
package used to be a dependency of `x11-base/xorg-server`, but since version 1.5,
it has to be emerged explicitly.

The default Ctrl-T hotkey doesn't work with OpenOffice!
-------------------------------------------------------

Start OpenOffice with the -K or --headless option.

Component 'stumpwm' not found
-----------------------------
Create source repository config for ASDF, e.g:
~/.config/common-lisp/source-registry.conf.d/my-asdf.conf 
with path to stumpwm directory like:
(:tree "~/build/stumpwm/")