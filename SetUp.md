Step 1):

First off, make sure you've got the necessary prerequisites, namely sbcl, clx
and autoconf. Under debian/Ubuntu just type (as root):

    # apt-get install sbcl sbcl-doc cl-clx-sbcl cl-ppcre autoconf texinfo

Package names vary from distro to distro but your distribution should come with
a package manager so search through the database for the right packages. If that
doesn't work, get the source and install that.

Step 2):

Get stumpwm from [[Git]]. Switch to the directory you want your stumpwm
directory to be downloaded into and type:

    $ git clone git://git.savannah.nongnu.org/stumpwm.git

Step 3):

Now cd to your stumpwm dir and type:

    $ autoconf

If this doesn't work you need to install autoconf, (`apt-get install autoconf` under Debian/Ubuntu)

When that's done, you'll have an executable configure script, so type (configure also takes the arguments `--with-lisp=<sbcl|clisp>` and `--with-ppcre=/path/to/cl-ppcre`):

    $ ./configure && make

If this works without problem you should have an executable `stumpwm` file in
the current directory.

If this doesn't work, make sure you read step 1 and you've got the necessary
software on your system.

If you're still not having any luck there's another route, but you'll need
gnupg, so download and install that (`apt-get install gnupg`, for example).

Next type this:

    $ sbcl

    (require 'asdf)
    (require 'asdf-install)
    (asdf-install:install 'clx)
    (asdf-install:install 'cl-ppcre)


Then press Ctrl+d a couple of times to leave sbcl and try typing `make` again.
Note: if you've installed the debian package for StumpWM before, apt-get remove
it just to make sure, and also look in
/var/cache/common-lisp-controller/1000/sbcl/local/[wherever-you-downloaded-stumpwm]
and remove any .fasl files you find there.

If you've done all of the above things and tried everything again from the start
then go to irc.freenode.net #stumpwm and ask sabetts for help, but you shouldn't
really be having any trouble by now.

Step 4):

Now you've got a binary compiled you might want to put it in your $PATH
somewhere (e.g. /usr/local/bin), so type (as root):

    # install path-to-stumpwm/stumpwm /usr/local/bin/

or ln -s instead of cp to symlink it.

Step 5):

Finally you just need to tell X to launch StumpWM, so you need to add a line to
your .xinitrc. If you don't already have one, you can just type:

    $ echo "exec stumpwm" >> ~/.xinitrc 

Note: this will only work if you copied the `stumpwm` binary to somewhere in
your $PATH. For a local install, supply the full path, e.g.
/your/home/dir/stumpwm/stumpwm

If you already have one then use your favourite text editor to add `exec
stumpwm` to the end, or replace any existing window manager (e.g. ratpoison) you
have there.

Step 6):

Restart X, any way you like (e.g. Ctrl+Alt+Backspace). If you're running a login
manager like GDM then choose "Launch .xsession script" from the Sessions menu -
for this reason I have a symlink for ~/.xsession to ~/.xinitrc, i.e.:

    $ ln -s /your/home/dir/.xinitrc /your/home/dir/.xsession

StumpWM should launch, with a friendly message in the top right. Press "Ctrl+t,
?" for a quick list of keys to get you started. You can add your own shortcuts
in stumpwm/users.lisp . See [[Customize]].

Again, if you're still stuck, ask for help. :)

### Old Methods 

Read the README from CVS. Keep in mind, though, that in order for the SBCL
script to work, you need to add the following lines to ~/.sbclrc:

```cl
    ;;; If the first user-processable command-line argument is a filename,
    ;;; disable the debugger, load the file handling shebang-line and quit.
    (let ((script (and (second *posix-argv*)
                (probe-file (second *posix-argv*)))))
    (when script
    ;; Handle shebang-line
    (set-dispatch-macro-character #\# #\!
                            (lambda (stream char arg)
                             (declare (ignore char arg))
                             (read-line stream)))
    ;; Disable debugger
    (setf *invoke-debugger-hook*
        (lambda (condition hook)
          (declare (ignore hook))
          ;; Uncomment to get backtraces on errors
          ;; (sb-debug:backtrace 20)
          (format *error-output* "Error: ~A~%" condition)
          (quit)))
    (load script)
    (quit)))
```

On some Linux, SBCL has been reported to be very slow when CPU load is high,
making Stumpwm almost unusable. Rebuilding SBCL from source seems to fix this
issue.

## Alternative Setup ##

1. Get the StumpWM sources.
2. Symlink stumpwm.asd to ~/.sbcl/systems.
3. Change the last line in .xsession from "exec ratpoison" to "exec stumpwm".
4. Create an executable file "stumpwm" somewhere in your $PATH with the following contents:

```sh
    #!/bin/bash -e
    # We need to be bash for `type -p'.
    x="$HOME/.sbcl/cores/stumpwm-$(cksum $(type -p sbcl) | cut -d ' ' -f 1).core"
    if  test ! -e "$x" ||
        (   for i in "$(dirname $(readlink ~/.sbcl/systems/stumpwm.asd))"/*.lisp
            do  test "$x" -ot "$i" && exit 0
            done; exit 1 )
    then sbcl --disable-debugger --eval "(mapc 'require '(asdf stumpwm))" --eval "(save-lisp-and-die \"$x\" :toplevel 'stumpwm:stumpwm)"
    fi
    exec sbcl --core "$x"
```

The primary advantage of this method over the previous one is that it uses a
core file, which boots significantly faster.

It automatically creates a new core file whenever you update the source code,
and names the core files after the particular version of SBCL that you're using,
so that if your $HOME is shared across multiple hosts with incompatible versions
of SBCL installed, it will still work.

## NetBSD Setup ##

If you have pkgsrc-current from http://www.pkgsrc.org and pkgsrc-wip from
http://pkgsrc-wip.sourceforge.net/ set up under your pkgsrc directory (and keep
it updated), installing StumpWM is simply a matter of:


    cd /usr/pkgsrc/lang/clisp && make PKG_OPTIONS.clisp=mit-clx && make install
    cd /usr/pkgsrc/wip/stumpwm && make install

Note: You can substitute mit-clx for new-clx but one or the other is required,
otherwise you may get XLIB errors when trying to compile stumpwm. The most
recent patch (patch-ac) fixed a ./configure error where the --x-includes and
--x-libraries weren't being passed to the configure script in the clisp work
directory. See: http://pkgsrc.se/lang/clisp and the entry made on 2008-03-13 for
details.

## Using clbuild with stumpwm and swank ##

I thought I would throw this out there as I have spent some time recently
getting this working. I had used the stumpwm binary built with the configure &&
make dance, but it does not run swank in the background so the fabulous facility
of running slime-connect and hacking the live window manager was not available.
That and having read about clbuild I wanted to get it working.

One advantage of using this system, is that you will have a working clbuild
implementation at the end of this as well as a working stumpwm, and clbuild
makes possible all those things you could never get working with asdf-install
because of stale packages etc.

Btw. This is just how I managed to get things working on my system. I already
had the git checkout for stumpwm, so I did not change this. I have a feeling
that stumpwm is included in one of the extended package groupings for stumpwm.

I personally use a src subdirectory in my home directory for all of this.

### Installing clbuild ###
This info (and lots more) can be found here:
http://common-lisp.net/project/clbuild/ in the Download and Usage heading. Btw.
clbuild at this point is still sbcl oriented, although it can also build clisp
and clozure CL.

One note: The directions on the project page on the whole are correct, but seem
to be slightly off on some of the details. Below is what worked for me (as of 7
Aug. 2008)

1. do the darcs checkout:

    $ cd ~/src
    $ darcs get http://common-lisp.net/project/clbuild/clbuild

2. Check that you have all the apps that it needs:

    $ cd clbuild
    $ chmod +x clbuild
    $ ./clbuild check

This will give you a list of what is still missing. Btw. if you find yourself
missing sbcl, you can download a binary from the sbcl.org site or if you are on
a debian-based linux system punch this in:

    $ sudo aptitude install sbcl build-essential

That second installs all the essential header files to basically do any
compiling. Thanks to eirik on the #lisp for sorting me out on this. If you are
not using a debian based distro, just make sure you have the needed header files
and compilers etc. to do basic compilations.

3. Personally I ran the standard stuff

    $ ./clbuild update --main-projects

4. And then I thought it would be a good idea to build a nice recent sbcl

    $ ./clbuild update sbcl
    $ ./clbuild compile-implementation sbcl

This gets busy for a while, if you want all the projects sorted out at the same
 time

    $ ./clbuild world --main-projects

Both give a lot of output and eventually finish, and you have a shiny new sbcl
 ready to go, and you don't have to worry about clx, cl-ppcre etc. because they
 are considered part of the standard packages for clbuild. Btw. that takes a
 while is an understatement, they take a long time, like over an hour. Compiling
 just the sbcl is muuuuch shorter.

5. To run the new lisp you just have to do:

    $ ./clbuild lisp 

Now that that is up and running, lets get stumpwm. If anyone knows of the
clbuild way to do this, please let me know.

### Getting StumpWM sources #
Other places on this wiki have instructions on this, such as the top
of this page, but here is what I did:

Check the sources out with git

    $ cd ~/src
    $ git clone git://git.savannah.nongnu.org/stumpwm.git stumpwm

One problem I have bumped into is that when you try and (require :stumpwm) with
the clbuild lisp prompt after linking below it will give a fatal error while
looking for version.lisp in the stumpwm directory. You need to at least
configure the stumpwm package on its own, and for that you will need autoconf,
and makeinfo. On debian based machine this will install what you need:

    $ sudo aptitude install autoconf texinfo
    $ cd ~/src/stumpwm
    $ autoconf
    $ ./configure

And that should leave you ready to go on with the next clbuild bit.

### Getting clbuild to see the project ###

We have the sources. Now we want to link the stumpwm directory into the clbuild
source directory, again I am assuming that the projects are residing in the same
subdirectory. Of course adjust as needed (absolute paths etc.)

    $ cd ../clbuild/source
    $ ln -s ../../stumpwm ./

This lets clbuild see the stumpwm project/directory, now we need to register the
asd file:

    $ cd ..
    $ ./clbuild register-asd stumpwm

And it goes and finds the directory, and registers the .asd file in the system
directory.

Now you have stumpwm just a (require :stumpwm) away in a very up to date sbcl.
Btw. if you have been running stumpwm separately (as I had been) you will need
to ditch your .fasls as they will not be compatible with the new version of sbcl
(most likely).

    $ cd ~/src/stumpwm
    $ find . -iname \*.fasl -exec rm {} \;

### Setting up .xinitrc for stumpwm ###

This one took some getting sorted, and this is what works for me. Here is my
xinitrc.stumpwm without all the comments:

    #!/bin/bash
    exec $HOME/src/clbuild/clbuild lisp --load $HOME/bin/startstump

And here are the complete contents of $HOME/bin/startstump

    ;; -*-lisp-*-
    (require :asdf)
    (require :stumpwm)
    (require :swank)
    (swank-loader::setup)
    ;;(asdf:oos 'asdf:load-op 'swank)
    (swank:create-server :dont-close t)
    ;;(asdf:oos 'asdf:load-op 'stumpwm)
    (stumpwm:stumpwm)

    $ cd
    $ ln -s xinitrc.stumpwm .xinitrc

And that works for me. I personally login to a shell prompt and then call startx
manually because there are certain things that are not handled when using a
display manager to handle my system login, or at least I have not figured out
how to get them to do the right thing, and can't be bothered (ssh agent stuff,
and dbus launching etc.).

If you are using a display manager, then the xinitrc.stumpwm needs to be linked
to .xsession

    $ cd 
    $ ln -s xinitrc.stumpwm .xsession

And then it should be picked up by xdm, gdm, and kdm from what I remember,
although gdm has a bit of a hissy fit about the override, while kdm just adds it
to the list quite sensibly.

That should about cover it. I hope this works for you, and enjoy. I am thrilled
to have this working because clbuild is such a nice piece of software esp. for
maintenance as updating sbcl and packages is just a matter of

    $ ./clbuild world 

and cleaning out old fasls is

    $ ./clbuild clean stumpwm

### Hacking it with slime (slime-connect) ###

This was very easy when I figured it out. All you do is take your current "where
do I find sbcl, slime etc" settings in your .emacs (or other init file) and
substitute the output from:

    $ ./clbuild slime-configuration

This blurps out the needed elisp. I commented out the call to (slime) as this is
not what you want, but the rest is. Your fuzzy completion settings etc. can be
left alone, and they will still work, just the initialization settings for slime
should be replaced with the output from the above command.

Once that is in your .emacs and you have evaluated it, or have restarted emacs,
all you have to do (assuming you are in a running stumpwm instance with your
emacs) is:

    M-x slime-connect
    Return
    Return

And you will be hacking in the stumpwm environment. Btw. remember to:

    ,
    change-package
    stumpwm

So your hacks actually take effect.

#### "protocol version mismatch"  ####

I ran into this and similar messages when I was trying to get things working,
and googling found this irc session.

http://bespin.org/~nef/logs/lisp/08.03.18

According to the excellent advice in the irc session this line fixed the
problem. I mention it only because if you are having problems connecting to
other swank servers you have running putting this in the swank setup code this
might solve the problem.

    (swank-loader::setup)

Hope this helps someone, and if you find errors please just correct them here,
or post a complaint to the stumpwm mailing list which I follow, and will
probably act on.

#### StumpWM on OpenSolaris ####

On recent versions of OpenSolaris (as of `snv_101a`), with StumpWM running on
SBCL, applications such as firefox tend to hang when typing quickly. The reason
for that, is that Solaris has something called IIIF, a framework for inputting
text in different character sets. As of `snv_101a`, it's somewhat broken. The
framework hooks into GTK and then talks to a background daemon, however, when
using StumpWM that daemon isn't running and applications stall. See this forum
thread for more detail:

http://www.opensolaris.org/jive/thread.jspa?threadID=83106&tstart=0

A nice workaround, if you don't need all the different charsets, is to put the
following into your ~/.profile and disable IIIF completely.

    GTK_IM_MODULE=gtk-im-context-simple
    export GTK_IM_MODULE

That stops GTK from loading the IIIF framework that tends to stall applications
while typing fast.
