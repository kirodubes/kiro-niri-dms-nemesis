# kiro-niri-dms-nemesis — Claude project instructions

**This is kiro-niri-dms-nemesis, the testing twin of `~/KIRO/kiro-niri-dms`** (cloned with full history from
production `f1a5411`, 2026-12-02). Package `kiro-niri-dms-nemesis` (build dir
`~/KIRO-PKG-BUILD-APPS/kiro-niri-dms-nemesis`, flow `flow-kiro-niri-dms-nemesis`, nemesis_repo) provides/conflicts
`kiro-niri-dms`: an opt-in swap, never on an ISO list. It pilots **layered defaults** for niri (MASTER_TODO P2, same
pattern as `kiro-hyprland-impasto-nemesis`): the user's `config.kdl` is the loader
(`usr/share/kiro-niri-dms-nemesis/loader.kdl`) that includes the golden copy
`/usr/share/kiro/kiro-niri-dms/kiro-niri-dms/config.kdl`, then `keyboard.kdl`, `custom.kdl`, `kirotux-appearance.kdl`.
The session wrapper creates a missing folder from skel, swaps unedited configs (hashes in `shipped-hashes.txt`,
normalised by `usr/share/kiro-niri-dms-nemesis/normalise`), keeps unedited `scripts/*.sh` and the loader current, and
falls back to `.kiro-fallback.kdl` when the golden copy is missing. Edited configs are left with `LAYERED-DEFAULTS.txt`.
`etc/skel` stays identical to production except `scripts/keyboard-from-installer.sh` (writes `keyboard.kdl` under the
loader) and, since 2026-12-05, the AZERTY workspace binds in `cfg/keybinds.kdl` (Mod+eacute …). **Hold (Erik, 2026-11-29): nothing from here goes to production until Erik lifts it.**

**Sync direction: production → twin, before every nemesis flow** (as the impasto twin). Remote `production` =
`~/KIRO/kiro-niri-dms`: `git fetch production && git merge production/main` first, so new production versions of
`config.kdl`/`cfg/`/`scripts/` are in the hash list. Test plan + run record:
`Kiro-HQ/Kirotux/LAYERED-DEFAULTS-TESTPLAN.md`.

**Known gaps:** the premium app (`kirotux-niri-premium`, `knp_niri.py` `Edition.cfg()`) reads current values from the
user's `cfg/*.kdl`, which go stale under the loader (keyboard layout now in `keyboard.kdl`). It only reads them: its writes go to
`kirotux-appearance.kdl`, which the loader includes last, so settings still apply. DMS and mako race for the
notification name (production too). The fallback notification's `-a Kiro` (`ea40596`) was not run on riker. Not tested here:
U10 (bind override, not visible over IPC), U17 (premium app not installed on the test SSD).


**Break test (every test round, Erik 2026-12-03):** `~/.bin/kirotux-break-test.sh --host <box-ip> kiro-niri-dms-nemesis` on the box with this package installed (shared login cases + this twin's `cases_kiro-niri-dms-nemesis`); add cases there when a round adds something new. It builds its "ISO install" homes from the golden copy with `kiro_final`'s Calamares strip applied.

## Overview
Config package for the **Kiro niri + DankMaterialShell edition** — the Material-3 member of the
KIROTUX Wayland line, sibling to [kiro-niri](../kiro-niri-noctalia/CLAUDE.md) (noctalia-shell) and
[kiro-ohmyniri](../kiro-ohmyniri/CLAUDE.md) (waybar/kiro-hyprland look). Same niri compositor, DMS
as the shell. Public, open-core, shipped via `nemesis_repo`. Research on the niri line lives in
`Kiro-HQ/Kirotux/study-of-niri.md`.

## Edition spec (the WM-variable matrix)
- **Compositor:** niri (scrollable-tiling, Smithay-based — *not* wlroots).
- **Config language:** KDL. `etc/skel/.config/kiro-niri-dms/config.kdl` `include`s `cfg/*.kdl`
  (`animation, autostart, keybinds, input, display, layout, rules, misc`). Edit the `cfg/` file,
  not a monolith. niri is pointed at this folder by the `kiro-niri-dms-session` wrapper via
  `NIRI_CONFIG`.
- **Desktop shell:** **DankMaterialShell (DMS)** — a Quickshell + Material 3 shell (`dms-shell`
  from Arch `extra`). Provides bar, launcher (spotlight), lock, notifications, wallpaper, control
  center, session menu, polkit agent. Driven over `dms ipc call <target> <function>`
  (docs: danklinux.com/docs/dankmaterialshell; local `IPC.md` in the upstream clone). Started with
  `dms run`.
- **Autostart:** `dms run` (llvmpipe under VirtualBox), `kiro-kvantum-default`, the first-login
  keyboard-from-installer script (`/etc/vconsole.conf` → `cfg/input.kdl`) (+ the guarded first-run wallpaper script, explicit
  `xdg-user-dirs-update`, the xwayland-satellite bridge, + the archiso-gated Calamares line). niri
  does **not** process `/etc/xdg/autostart`.
- **Theming:** DMS owns runtime accent colours (runs matugen internally) for its bar + GTK apps.
  niri's focus-ring is a **static** Kiro colour (DMS Material default `#d0bcff`), NOT matugen-driven
  — see gotcha below. Base GTK look + cursor (dark adw-gtk3, Bibata-Modern-Ice) shipped via
  `/etc/dconf/`, owned by `kiro-wayland-dotfiles` (this edition is a partial consumer — dconf only).
- **Dependency note:** `dms-shell` (+ `quickshell`, `dgop`, `accountsservice`) all
  come from **Arch `extra`** — nothing repackaged by Kiro. `matugen`, `cava`, `kimageformats` added.
  `power-profiles-daemon` is an **optdepend** (DMS `powerprofile` IPC); `tuned-ppd` rejected (it
  conflicts with `power-profiles-daemon`).

## Keybindings
- niri-native window/column/workspace management (column model: `focus-column-*`, `move-column-*`,
  consume/expel) **kept verbatim**; Kiro's app scheme layered on a collision-free space: CTRL+ALT
  launchers + SUPER+F1..F12 + `kiro-keybindings` on SUPER+CTRL+S.
- Shell binds route to DMS: launcher `spotlight toggle`, control center `control-center toggle`,
  settings `settings toggle`, lock `lock lock`, wallpaper `dankdash wallpaper`, clipboard
  `clipboard toggle`, notifications `notifications toggle`; media/volume/brightness via
  `audio`/`mpris`/`brightness` targets.
- `keybindings.txt` mirrors `cfg/keybinds.kdl` — keep them in lockstep; a duplicate-chord scan must
  pass. (`kiro-keybindings` knows niri: it opens this edition's `keybindings.txt` through `NIRI_CONFIG`, since
  2026-10-10.)
- Mod = Super. Belgian `be,us` layout (matches the rest of the Kiro line).

## Patterns / gotchas
- **DMS pins its generated niri colour/blur includes to `~/.config/niri/dms/`** — a hardcoded path
  (`core/cmd/dms/commands_setup.go`) that this edition's own-folder design does NOT use. So do
  **not** add any `include "./dms/*.kdl"` line (it would fail `niri validate`). The trade: niri's
  focus-ring is static instead of wallpaper-derived. DMS still themes its bar + GTK apps fine.
- niri `spawn` is **argv, no shell**; use `spawn-sh "…"` for the `dms ipc call …` binds and the
  archiso-gated installer line.
- niri has **no native lock/idle** — DMS provides both; do not add swaylock/swayidle.
- `debug { honor-xdg-activation-with-invalid-serial }` is in DMS's own blessed niri config (needed
  for its notification actions / window activation) — keep it.
- Wallpaper is drawn by DMS into niri's backdrop via `layer-rule { match namespace="^quickshell$";
  place-within-backdrop true }` (DMS's Quickshell layer namespace is `quickshell`, **not** noctalia's)
  + `layout { background-color "transparent" }` — no separate wallpaper daemon.
- No DMS `settings.json` ships in skel. The `dms run` line writes `{"currentThemeName": "dynamic"}` only when
  `~/.config/dms/settings.json` does not exist yet, so the first login needs no `dms restart`, and exports
  `NIRI_CONFIG` (niri does not pass it on; without it DMS's `niri validate` checks `~/.config/niri/config.kdl` and
  shows "niri: failed to load config"). Both 2026-12-01. Wallpaper is
  branded once via `scripts/firstrun-wallpaper.sh` (guarded, polls for `dms ipc` readiness).
  The same script's `screen_off()` step sets DMS's screen-off to 15 min (`acMonitorTimeout` /
  `batteryMonitorTimeout` 900, only where still 0) — DMS's own default is never. Idle lock stays off.

## Sibling editions
- **`kiro-niri`** (noctalia-shell) and **`kiro-ohmyniri`** (waybar/kiro-hyprland look) — same
  compositor, different shells. All three ship **their own** config folder
  (`~/.config/kiro-niri-dms/` vs `kiro-niri/` vs `kiro-ohmyniri/`), session `.desktop`, wrapper and
  hook — **no shared files, no conflicts** — so all coexist and are picked per-login.
- The remove-hook un-hide of upstream "Niri" is guarded to only fire when neither sibling is still
  installed. **Known follow-up:** the siblings' own `.install` unhide checks don't yet know about
  `kiro-niri-dms.desktop`; patch them when they're next touched (would need rebuilding those pkgs).

## Build / delivery
- Source-of-truth for the config; delivered as the `kiro-niri-dms` package via
  `~/KIRO-PKG-BUILD-APPS/kiro-niri-dms/build.sh` (public recipe → `~/EDU/nemesis_repo/`). After
  editing here: rebuild the package (recipe `build.sh` or `flow-kiro-niri-dms`), then the ISO to
  test a fresh install.
- See [KIROTUX/CLAUDE.md](../../KIROTUX/CLAUDE.md) for the full KIROTUX delivery architecture.
