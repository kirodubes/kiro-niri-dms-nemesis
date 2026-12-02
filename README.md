# kiro-niri-dms-nemesis

**Testing twin of [kiro-niri-dms](https://github.com/kirodubes/kiro-niri-dms).** The package
`kiro-niri-dms-nemesis` replaces `kiro-niri-dms` only when you install it yourself
(`sudo pacman -S kiro-niri-dms-nemesis`). What it tests: Kiro's niri defaults load straight from the package, so
updates reach you without copying files. At your next login, a `~/.config/kiro-niri-dms/config.kdl` and `cfg/` you
never edited get a short loader as `config.kdl` (the old file is kept in `.kiro-before-layered-<date>/`). Your own
changes go into `custom.kdl`; the keyboard layout from the installer goes into `keyboard.kdl`. An edited config is
left as it is, with a note `LAYERED-DEFAULTS.txt`. A user who has no `~/.config/kiro-niri-dms/` at all (the edition
was installed after the user was made) gets one at login, instead of a niri session without DMS.


The **niri + DankMaterialShell edition** of Kiro — the scrollable-tiling, Material-3 member of
the Kiro Wayland line (sibling to [kiro-niri](https://github.com/kirodubes/kiro-niri) and
[kiro-ohmyniri](https://github.com/kirodubes/kiro-ohmyniri)).

## What it is

A configuration package: the source-of-truth config tree for Kiro's niri "DMS" edition. niri is a
scrollable-tiling Wayland compositor; the desktop shell (bar, launcher, lock screen,
notifications, wallpaper, control center, session menu, polkit agent) is provided by
**DankMaterialShell (DMS)** — a Quickshell + Material 3 shell — driven over
`dms ipc call <target> <function>`. niri is the compositor; DMS is everything else.

This is the sibling of `kiro-niri` (same compositor, [noctalia-shell](https://github.com/noctalia-dev/noctalia-shell)
instead of DMS). All three niri editions coexist on one system, each in its own config folder,
picked per-login.

## What it ships

- `etc/skel/.config/kiro-niri-dms/` — the niri config, modular: `config.kdl` `include`s
  `cfg/*.kdl` (`keybinds`, `input`, `layout`, `rules`, `misc`, `animation`, `autostart`,
  `display`), plus a `keybindings.txt` cheat sheet, the Kiro wallpaper (`bg/kiro.jpg`) and a
  first-run script that points DMS's wallpaper at it.
- `usr/bin/kiro-niri-dms-session` + `usr/share/wayland-sessions/kiro-niri-dms.desktop` — the
  "Kiro Niri DMS" login entry, which points niri at this edition's own config folder.
- A pacman hook that keeps upstream's plain "Niri" session hidden.

## How to install

```sh
sudo pacman -S kiro-niri-dms
```

`kiro-niri-dms` depends on `niri` + `dms-shell` (both in Arch `extra`) plus the usual
Wayland helpers. On a fresh login niri starts DMS (`dms run`), which paints the bar and
wallpaper and derives its Material palette from it. Press **Super + Ctrl + S** for the searchable
keybindings cheat sheet, or **Super + Shift + /** for niri's built-in hotkey overlay.

A pristine copy of the config is kept at `/usr/share/kiro/kiro-niri-dms/` so it can be restored.
