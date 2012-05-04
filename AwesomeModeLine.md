Intro
-----

An attempt to create a more powerfull mode-line.
It has nothing to do with the awesome window manager except that it tries to be awesome.
I'm doing the initial development in a separate project.
I do this because I think that I won't be able to reuse that much code from
the original mode-line (except for the formatting part) and because I
want to learn to create a clx application from scratch.

Planned Features
----------------

* A cell type that can display graphical meters (for cpu, battery, ...)
* A compatible cell type (text-cell) that can display text like the standard mode-line)
* Generally add more support for the rat. I have a clit-mouse and really like to use it for some purposes.
* A graphical pager cell.
* Implement a "notification area" as described by freedesktop.org (might get a little complicated as I'll have to implement XEMBED afaik).

Partially Done
--------------
* Abstract model for widget-like objects, which I called cells, that can be displayed in
  the mode-line and interacted with. It should be easy to extend by people who like to.
* A cell type for a window list that is clickable.

Download & contribute
---------------------

Git the code:

    git clone http://hcl-club.lu/~enigma/files/code/awesome-mode-line.git/
