[UPDATE] Current, since stumpwm is in a git repo is needed to change the sh
`go-update' function, changing `cvs up' for `git pull origin' --
[Exal](http://stumpwm.antidesktop.net/cgi-bin/wiki/Exal)

```sh
    #! /bin/sh
    # ``start-stumpwm.sh'' created on Saturday February 03, 09:56PM 2007 by simias
    # Last update: <Friday May 18, 06:46PM 2007 by simias>


    # stumpwm directory, supposed to be cvs directory (with the ChangeLog, the .lisps stumpwm.sbcl etc...)
    stumpwm_dir="/home/simias/dev/lisp/stumpwm"
    # name of the log file to redirect lisp output into
    stumpwm_log="stumpwm.log"

    # function called for updating stumpmw
    do_update()
    {
        # go to the stumpwm dir
        cd "$stumpwm_dir"
        # cvs update
        cvs up
        # generate stumpwm.info (optional)
        makeinfo stumpwm.texi
        # remove fasls, forcing recompile
        rm -f *.fasl
    }

    export DISPLAY=${DISPLAY:-':0.0'}
    message='What do you want to do?'

    while :
    do
        # pop up window
        xmessage -buttons 'Start stumpwm','Start twm','Xterm','Update stumpwm','Display stumpwm log tail','Quit','Restart this script' -default 'Start stumpwm' -nearmouse "$message"
        ret=$?
        # the return value is 100 + <button number>
        # so here, 'Start stumpwm' is 101, 'Start twm' is 102 etc...
        case $ret in
        # 'Start stumpwm'
        "101")
            cd ~
            # this starts stumpwm itself, change if you don't use 'stumpwm.sbcl' in the repository
            # you can also remove the '2>&1 > $stumpwm_log' if you don't want to send the output
            # to the log file
            ${stumpwm_dir}/stumpwm.sbcl > $stumpwm_log 2>&1
            message='Stumpwm exited'
            ;;
        # 'Start twm'
        "102")
            cd ~
            # this starts twm (default window manager for X11)
            # you can of course change this to ratpoison or any other window manager
            twm
            message='twm exited'
            ;;
        "103")
        # 'Xterm'
            xterm&
            ;;
        # 'Update stumpwm'
        "104")
            # call do_update() above
            do_update
            # then print the head of the changelog in the pop up window
            # 200 is the number of lines printed
            # you can change 'head -n 200' to 'cat' if you want to print the whole ChangeLog
            message=`head -n 200 "$stumpwm_dir/ChangeLog"`
            ;;
        # 'Display stumpwm log tail'
        "105")
            message=`tail -n 200 $stumpwm_log`
            ;;
        # 'Quit'
        "106")
            # exit the script
            exit 0
            ;;
        # 'Restart this script'
        "107")
            # executes this script
            # this can be usefull if you make changes to this script
            # and want to update an already running instance without exiting (and possibly exiting X if called from .xinitrc)
            exec $0
            ;;
        *)
            message="Unknown event ($ret)"
        esac
    done
```