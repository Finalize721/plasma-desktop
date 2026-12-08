# MRU Task Manager (experimental)

Based on KDE Plasma Desktop **6.8.4**. Adds the existing
`TaskManager.TasksModel.SortLastActivated` mode to the icons-and-text task manager.
The separate build uses the applet ID `org.kde.plasma.mrutaskmanager`; no stock
Plasma files are intended to be replaced.

## CachyOS / Arch Linux

Use a normal user account, not root. Install from the root of this checkout:

```sh
cd mru
makepkg -si
```

If `makepkg` is missing its standard toolchain, install `base-devel` using
your normal package manager first. Do not mix packages from incompatible Plasma
versions. The build is deliberately limited to two parallel jobs (override
with the MRU_JOBS environment variable if necessary). Pacman installs the
resulting package and tracks its files.

Log out and back in after installing. Add the **MRU Task Manager** (German:
**MRU-Fensterleiste**) widget alongside the existing task manager first.
In its settings, choose Behavior > Sort > By last activation. The new string
may appear in English. Disable grouping for individual window ordering.
Disable reverse mode to put the newest active window first in a horizontal
left-to-right panel. Test with several windows and Alt+Tab.

## Removal

Remove the MRU widget from the panel, then run:

```sh
sudo pacman -R plasma-mru-taskmanager
```

Log out and back in. The original widget should remain available.

## Status

Experimental, not yet compiled or runtime-tested on Plasma 6.8.4 / Wayland.
The build intentionally checks the installed Plasma version. After an upstream
upgrade, remove the package or rebuild a corresponding source version.
Existing upstream features are retained in source; their behavior and
translations in the independent applet still need verification.
This fork is not an official KDE release.

Original KDE authors and GPL licensing are preserved.
