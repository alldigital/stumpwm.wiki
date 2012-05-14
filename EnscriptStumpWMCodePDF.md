Creating all Stumpwm lisp file's pdf
------------------------------------

```sh
	sdir=/path/to/stumpwm
	enscr="enscript -G2r  -Eelisp "   # 125 pages
	enscr="enscript -G2r -U2 -Eelisp "   # 72 pages

	for f in $(sed -n 's@.*(:file "\(.\+\)").*@\1@pg'  $sdir/stumpwm.asd) ; do
       $enscr -p $f.ps  $sdir/$f.lisp
       ps2pdf $f.ps $f.pdf
       rm -f $f.ps
	done

	mv events.pdf elvents.pdf
	pdftk $(sed -n 's@.*(:file "\(.\+\)").*@\1.pdf@pg'  $sdir/stumpwm.asd | sed 's@events.pdf@elvents.pdf@')  cat output  stupwmcode.pdf
	rm -f $(sed -n 's@.*(:file "\(.\+\)").*@\1.pdf@pg'  $sdir/stumpwm.asd | sed 's@events.pdf@elvents.pdf@')
```