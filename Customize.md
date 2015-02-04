When [[StumpWM]] starts up, it will load the contents of your init file. Place your hacks there.

[[StumpWM]] recognizes these names/locations for its init file, in order:
* the Unix-traditional `~/.stumpwmrc'. This is the one commonly referenced in documentation;
* an Emacs-style `~/.stumpwm.d/init.lisp'. Note: this is a new development in the Git codebase as of 2015-02-04;
* an XDG-style `~/.config/stumpwm/config', for consistency with XDG applications or environments;
* a system-wide default `/etc/stumpwmrc'.

Only the first init file will be read and used. In each case, the file (and/or its path) must be created.

There are also several hooks you can use to attach your hacks. Read the source or stumpwm.info for details.

[[StumpWM]] includes a sample `~/.stumpwmrc` called `sample-stumpwmrc.lisp`. [You can view an online copy here](https://github.com/stumpwm/stumpwm/blob/master/sample-stumpwmrc.lisp)

There are many example .stumpwmrc files floating around the internet, Google is useful in setting up here. I've removed many of the old links since they appear to have suffered bitrot.  If you would like to re-add your rc, just edit this wiki and link to a github gist, with a brief description of any goodies you've hacked up. Please try to follow the example below.
## Contributed StumpWM RC files:
* [dbjergaard](https://gist.github.com/dbjergaard/3901500): Includes snippets picked up from the internet, this isn't the version I'm using now, but it shows how a typical RC file can be laid out.
* [alezost](https://github.com/alezost/stumpwmrc): an example of ".stumpwmrc" split into several files
* [billzimmerly](https://gist.github.com/dbjergaard/8776184): Show's how to create a custom app menu and run conky