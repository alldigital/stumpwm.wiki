After some initial frustrations, I got StumpWM working with the new Ubuntu LTS (12.04 Precise Pangolin).

#Objective
Get StumpWM working with Gnome, so we can use gnome-panel. (I installed "gnome-session-fallback", I'm not sure if this is required...)

#Caveats
This config initially doesn't load correctly, for some reason. StumpWM loads and shows its greeting message, but the prefix key doesn't work and the background is black. However, restarting the X server with Ctrl-Shift-Backspace makes everything (re)load correctly and then everything works perfectly.

#Preview
Here's what the end result looks like:
[StumpWM screenshot](http://i.imgur.com/ZVWeR.png)

#Config
## /usr/share/xsessions/gnome-stumpwm.desktop
    [Desktop Entry]
    Name=GNOME StumpWM
    Comment=This session logs you into GNOME with StumpWM
    Exec=gnome-session --session=gnome-stumpwm --debug
    TryExec=gnome-session
    Icon=
    Type=Application
    X-Ubuntu-Gettext-Domain=gnome-session-3.0

## /usr/share/gnome-session/sessions/gnome-stumpwm.session
    [GNOME Session]
    Name=GNOME StumpWM
    RequiredComponents=gnome-panel;gnome-settings-daemon;
    RequiredProviders=windowmanager;
    DefaultProvider-windowmanager=stumpwm
    DefaultProvider-notifications=notify-osd
    DesktopName=GNOME

## /usr/share/applications/stumpwm.desktop
    [Desktop Entry]
    Type=Application
    Name=StumpWM
    Exec=stumpwm
    NoDisplay=true
    # name of loadable control center module
    # name we put on the WM spec check window
    X-GNOME-WMName=StumpWM
    # back compat only 
    X-GnomeWMSettingsLibrary=metacity
    X-GNOME-Autostart-Phase=WindowManager
    X-GNOME-Provides=windowmanager
    X-GNOME-Autostart-Notify=true
    X-Ubuntu-Gettext-Domain=stumpwm

#Using the new StumpWM config
Assuming you're using the default graphical lightdm login screen (or similar, such as gdm), simply log out, select the new StumpWM config, wait that things load incorrectly, then use Ctrl-Shift-Backspace to restart X. Then everything should (re)load correctly and you're good to go! Theoretically.