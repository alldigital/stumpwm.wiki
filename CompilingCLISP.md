The latest version of clisp should work. What comes with Ubuntu 8 works fine.
There is no reason you need to compile clisp from CVS. But if you want to,
here's how to do it.

You should link CLISP with the module new-clx.
The documentation mentions also mit-clx, but new-clx is better: is faster (written in C),
requires no fiddling with your X setup (re -nolisten-tcp), and it supports StumpWM's timers.
So use new-clx.

The installation steps to follow are:

Check that you have the prerequisites for CLISP: libsigsegv, libiconv, libreadline, gettext.

Download the [sources from SourceForge](http://sourceforge.net/project/showfiles.php?group_id=1355) and
follow the "unix/INSTALL" file:

    ./configure ---prefix=/where/you/do/want/it/installed --with-module=clx/new-clx --build build

If you want to change config.lisp, pass `--edit-config` to the above configure command.
Now copy everything to the prefix you said:

    cd build; make install

Then you can try to execute the program `clisp` and it should work.

CLISP and cl-ppcre
------------------
In the stumpwm configure script you must tell clisp where to find cl-ppcre using --with-ppcre.

clisp has its own RegEx library but cl-ppcre is cross-platform and requires no special code to run on sbcl, clisp and others. Therefore it was chosen.

StumpWM configure / compile for CLISP
-------------------------------------

To build stumpwm from source using clisp:

    ./configure --prefix=/home/user/local-installations/ --with-lisp=clisp --with-clisp=/install/path/clisp/bin/clisp --with-ppcre=/path/to/cl-ppcre/
    make; make install

Note that you should fill in the proper directory locations.
