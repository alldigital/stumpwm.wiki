Here is a list of bugs. If you'd like to submit one, please provide steps to reproduce if possible.

Bugtracker
----------
The official bugtracker on savannah: http://savannah.nongnu.org/bugs/?group=stumpwm

Focus and TK programs
---------------------
When running TK programs focus will sometimes be lost and revert to following the mouse. Steps to reproduce:

SDL_RESIZABLE windows
---------------------
SDL resizable windows don't always fill the frame. Sometimes they appear in the corner. They always behave correctly when unhiding them, however. The problems seems to happen when the window is first created and shown.

Epiphany
--------

Starting Epiphany, or starting stumpwm while Epiphany is running,
causes clisp to immediately terminate.  Reported by twb on Debian Sid,
AMD64 using

* clisp 1:2.43-1
* epiphany-browser 2.20.2-1
* stumpwm 1:20071129-1

