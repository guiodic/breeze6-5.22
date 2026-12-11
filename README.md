# Breeze 5.22 for Plasma 6

![Breeze 5.22](Screenshot_2026-12-01_08.25.03.png)

The Breeze 5.22.5 palettes and compiled cursors are taken from KDE's
[v5.22.5 release](https://github.com/KDE/breeze/tree/v5.22.5). The Qt Widgets
style and KWin decoration use current Qt and KDecoration3 APIs with the
historical sizing, button shading and window decoration defaults.

Each component can be selected separately in Plasma's System Settings.

| Component | Name or ID |
| --- | --- |
| Application Style | Breeze 5.22 (Qt style key `Breeze-5.22`) |
| Plasma Style | Breeze 5.22, Breeze Light 5.22 and Breeze Dark 5.22 |
| GTK applications | Breeze-5.22 and Breeze-Dark-5.22 |
| Window Decorations | Breeze 5.22 (`org.kde.breeze522`) |
| Colors | Breeze, Breeze Light, Breeze Dark and Breeze High Contrast, each with the 5.22 suffix |
| Cursors | Breeze 5.22 (`breeze_cursors_522`) and Breeze Light 5.22 (`Breeze_Snow_522`) |

All components can be installed alongside the distribution's Breeze packages.

Choose **Breeze 5.22** in **Application Style** for application menus and
buttons. **Plasma Style** controls the panel, launcher and other shell widgets
through the bundled Plasma desktop themes.

## Global Theme

Choose **Breeze 5.22** in **System Settings → Colors & Themes → Global Theme**
to apply its color scheme, Plasma style, cursor, KWin decoration and Qt
Widgets style together. To apply the same global theme and select the bundled
GTK theme in one command, run this from your Plasma session with
`kde-gtk-config` installed:

```sh
breeze522-apply-theme
```

Plasma's Global Theme panel does not select GTK themes. You can also select
**Breeze-5.22** under **Application Style → Configure GNOME/GTK Application
Style**.

## Qt Quick Controls

To use Breeze-5.22 in Qt 6 apps built with Qt Quick Controls, select both the
QML module and the Qt Widgets style plugin. Set `QT_QUICK_CONTROLS_STYLE=org.kde.breeze522`
to select the QML controls and `QT_STYLE_OVERRIDE=Breeze-5.22` to select
the style plugin that recolors monochrome icons in highlighted menu items.

For example, close any running instance of System Settings and launch it
with both settings.

```sh
QT_STYLE_OVERRIDE=Breeze-5.22 \
QT_QUICK_CONTROLS_STYLE=org.kde.breeze522 \
systemsettings
```

In Plasma, selecting **Breeze-5.22** under **Application Style** also
selects the Qt Widgets plugin. To make both settings apply to the Plasma
session, add these exports to an executable `.sh` file in
`~/.config/plasma-workspace/env/`, then log out and back in.

```sh
export QT_STYLE_OVERRIDE=Breeze-5.22
export QT_QUICK_CONTROLS_STYLE=org.kde.breeze522
```


## GTK applications

Choose **Breeze-5.22** or **Breeze-Dark-5.22** in Plasma's GNOME/GTK
application style settings. GTK 4 reads the selection from
`~/.config/gtk-4.0/settings.ini` (under `$XDG_CONFIG_HOME` when set).

Apps that use libadwaita select Adwaita when they initialize. To try Breeze
in a GTK 3 or GTK 4 app, close any running instance and set the theme for
the new process:

```sh
GTK_THEME=Breeze-5.22 app-name
```

Use `GTK_THEME=Breeze-Dark-5.22` for the dark variant. Libadwaita apps can
still have widgets whose styling is supplied by libadwaita or the app.

To make this permanent, add

```
export GTK_THEME=Breeze-5.22
```

to a executable .sh file in an appropriate path (i.e. `~/.config/plasma-workspace/env`).

The package includes the GTK 2, GTK 3 and GTK 4 styles.

## Arch Linux

Install `base-devel` and `git`, then run `makepkg -srci` as a regular user from
the root of this repository. The `breeze6-5.22-git` package builds both Qt
styles and the KWin decoration and installs the Plasma and GTK styles.
Makepkg checks out the default Git branch. Run `makepkg -srci` again to update. 

An [AUR package](https://aur.archlinux.org/packages/breeze6-5.22-git) is available.

## Build manually

A full build requires Qt 5.15, Qt 6.11 or later, KDE Frameworks 5.102 and 6.30
or later, and KDecoration3. The dependencies are listed in the PKGBUILD.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr \
    -DKDE_INSTALL_USE_QT_SYS_PATHS=ON
cmake --build build --parallel
sudo cmake --install build
```

It also installs the palettes and cursors. Window decorations and the graphical
settings modules are built with Qt 6, which also installs the Plasma styles.
Building the GTK themes also requires sassc, Python 3 and Pycairo. Use
`-DBUILD_GTK_THEME=OFF` to omit them.
