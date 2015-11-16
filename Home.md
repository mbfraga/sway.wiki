Sway wiki. Work in progress. Contribute improvements, please.

## Differences from i3

Several i3 features [remain to be implemented](https://github.com/SirCmpwn/sway/issues/2).

* Runs on Wayland (duh)
* You can use your `floating_modifier` to resize and move tiled windows
* The features of the i3-gaps patches are supported on sway
* Sway handles things like output configuration (rather than something like xrandr)
* All commands can be used at runtime via sway-msg/i3-msg (including bindsym)

## FAQ

### Insert any question here

Update both sway and wlc and then try again. Look through [known issues](https://github.com/SirCmpwn/sway/issues) in sway. Look through [known issues](https://github.com/Cloudef/wlc/issues) in wlc.

### Insert any question here, and I use Nvidia

You have to use noveau.

### Enable logging

    sway -d 2> ~/sway.log

Upload this file to a pastebin and include it in bug reports, requests for support, etc.

### How do I configure multihead?

If you have several displays, you can configure them in your sway config file using the `output` command. `man 5 sway` and look for `output`.

### Why can't I run anything?

Are you trying to run x applications? You probably don't have xwayland installed.

### None of my keyboard shortcuts work!

Are you running sway on top of X11, with i3 already running? i3 will intercept any key presses that would otherwise be sent to sway, and if you use the exact same key bindings then sway will never get any of them.

### Why is my keyboard layout wrong?

You have to set the keyboard layout before starting sway, e.g. ```XKB_DEFAULT_LAYOUT=de sway```  
It is also possble to set other options known from ```setxkbmap``` with ```XKB_DEFAULT_{MODEL,LAYOUT,VARIANT,OPTIONS}```

### Why the trippy background? Alternatively, why is sway slow?

wlc does this. It can be turned off by setting WLC_BG to "0". Sorry, you can't use a custom wallpaper yet.

### How do I install on debian/ubuntu

A user has created a [sway install script](https://gist.github.com/nathanross/c962de32be11a93d0444) for debian stable (8.x, also known as debian "Jessie"), it's suggested that you only run it if you are familiar with bash and have reviewed the script in detail to understand what it is doing - it may be better to treat it as a walkthrough of the commands necessary to get Sway running. This script is not maintained by the Sway project.