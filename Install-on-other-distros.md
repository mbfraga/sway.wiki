**These guides are user-contributed and not supported by SirCmpwn.** For officially supported packages, see [the README](https://github.com/SirCmpwn/sway#from-packages). Carefully read any scripts before using them to install sway.

## Debian

[Sway install script](https://gist.github.com/nathanross/c962de32be11a93d0444) for Debian 8 stable (Jessie).   
[Installation guide](https://github.com/SirCmpwn/sway/wiki/Debian-installation-guide) for Debian 8 testing (Stretch).

## NixOs

Full Wayland support in NixOs is currently a work in progress.
Sway will only be pushed to nixpkgs when done. Until then, you can still compile it and use it using those nix expressions:

[wlc nix expression](https://github.com/gpyh/yarn/blob/master/pkgs/wlc/default.nix)  
[sway nix expression](https://github.com/gpyh/yarn/blob/master/pkgs/sway/default.nix) 

## Gentoo

Both live/-9999 (latest git version) and latest stable version are available from the TAJJADA overlay (layman):

```
layman -a TAJJADA
```

to add the overlay, followed by:

```
emerge sway
```

or, to get the latest development version from git:

```
emerge '=x11-wm/sway-9999'
```
Other ebuilds are also available in these overlays:
* https://github.com/zetok/zetok-overlay/
* maxik-overlay (layman)

## openSUSE

https://build.opensuse.org/project/show/X11:Wayland

## Void

https://wiki.voidlinux.eu/Sway

## Arch
Stable releases are now in [community](https://www.archlinux.org/packages/community/x86_64/sway/)

You can install the development version from the [AUR](https://aur.archlinux.org/packages/sway-git)

See [Arch Linux wiki](https://wiki.archlinux.org/index.php/Sway) for more info.

## Fedora
The latest stable version is available in Fedora copr.

Enable the repository via `dnf`:

```
dnf copr enable nrechn/Sway
```

Update repository:

```
dnf update
```

Install Sway:

```
dnf install sway
```
