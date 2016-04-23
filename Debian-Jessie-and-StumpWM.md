# Running on Debian Jessie

## Installing via package manager

BEWARE: The Debian Jessie stumpwm package has an [open issue](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=787119) which means that after you install, you will not be able to select StumpWM from the Gnome graphical log in screen.

If you fall foul of this bug, either remove the `NoDisplay=true` line from `/usr/share/xsessions/stumpwm.desktop`, or compile StumpWM.

## Compiling StumpWM

Although there is a [Debian package](https://packages.debian.org/jessie/stumpwm), I recommend compiling from scratch in order to have the latest and greatest, and to be able to update easily.  This is a matter of preference, of course.

I prefer SBCL to CLISP, as it's better-maintained, but you can apparently run with CLISP too.

```sh
sudo apt-get install sbcl autoconf # consider sbcl-doc and sbcl-source as well
git clone https://github.com/stumpwm/stumpwm.git # git source
cd stumpwm
curl -O http://beta.quicklisp.org/quicklisp.lisp # get Quicklisp
sbcl --load quicklisp.lisp --eval '(quicklisp-quickstart:install)'
;; at the prompt:
(ql:add-to-init-file)
(ql:quickload "clx")
(ql:quickload "cl-ppcre")
(sb-ext:quit) ;; or just ^D
autoconf
./configure --with-lisp=sbcl --prefix=/usr/local
make
sudo make install
```

Now create /usr/share/xsessions/stumpwm.desktop:

```
[Desktop Entry]
Encoding=UTF-8
Name=StumpWM
Comment=This session logs you into StumpWM
Exec=stumpwm
TryExec=stumpwm
Icon=
Type=Application
```

When you restart, you should see a StumpWM option.