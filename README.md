# Rosary for Omarchy

A candlelit sacred-art theme for [Omarchy](https://omarchy.org). Twenty
public-domain paintings cover all four sets of the Rosary: antique gold,
ultramarine ink and parchment tie the varied paintings together, with a small
crucifix cursor, a rosary-bead wait cursor, a gold crucifix badge for the lock
screen and boot splash, and matching terminal rice.

This repository is the visual theme only. It contains no scripts, hooks,
widgets or installers, and nothing in it runs when you install it. The optional
daily rotation, cursors, terminal rice and login chime live in a separate
companion repository, [omarchy-rosary-tools](https://github.com/whelanh/omarchy-rosary-tools).

![Rosary preview](preview.png)

![Rosary on a 21:9 desktop](previews/desktop.jpg)

## Install the theme

Install it like any other Omarchy theme: copy the repository URL into
*Install > Style > Theme* in the Omarchy menu, or run

```sh
omarchy theme install https://github.com/whelanh/omarchy-rosary-theme
omarchy theme set rosary
```

That gives you the palette, all twenty wallpapers, the lock-screen and Plymouth
badge, and the cursor files. Pick any of the paintings from Omarchy's background
picker; they are ordinary files in `backgrounds/`.

The theme installs as a normal Omarchy theme, so `omarchy theme update` pulls it
and `omarchy theme remove rosary` removes it.

## What is inside

| Piece | What it does |
| --- | --- |
| **Palette** (`colors.toml`, `btop.theme`, `icons.theme`, `chromium.theme`) | Ultramarine night, parchment text, antique-gold accent, oxblood for the Passion. Focused borders run gold to ultramarine, set by `hyprland_active_border` in `colors.toml` and rendered through Omarchy's own `hyprland.lua` template. |
| **Wallpapers** (`backgrounds/`) | All 20 mysteries as 3440×1440 gallery plates, built 21:9 so Omarchy's crop on ultrawide screens never cuts the painting or caption: the painting in a thin gold frame over a blurred, deeply muted echo of itself, captioned with its set and scripture. On 16:9 screens only the ink at the sides is cropped. |
| **Cursors** (`cursors/Rosary/`) | A 14-shape XCursor theme built around a small gold crucifix pointer, a hand with a cross at the wrist, an I-beam, rosary-bead wait and progress cursors, and matching resize shapes. Inherits Adwaita for anything not drawn. Omarchy's theme installer does not apply cursors; the optional tools do. |
| **Lock screen / boot badge** (`unlock.png`) | A gold crucifix in a ring with an ivory corpus and INRI scroll. Omarchy uses it as the lock-screen badge and Plymouth logo. |

![Rosary cursors](cursors/preview.png)

The badge in `unlock.png` is also the logo Omarchy uses for its Plymouth splash.
If you want it on the boot screen, the optional tools can repaint Omarchy's
standard splash with the Rosary badge and colours; it needs sudo and an initramfs
rebuild.

## The daily rotation

The theme on its own is static: you choose one of the twenty paintings in
Omarchy's background picker. The traditional weekday rotation is optional and
lives in the tools repository. On install there, `rosary-daily` puts the five
paintings of the day into `~/.config/omarchy/backgrounds/rosary/` and sets one
as the wallpaper. Keeping them out of the theme folder means a theme update
never touches them. A systemd user timer checks every fifteen minutes, so the
set changes shortly after midnight even if the machine stays on. If you use the
`dizziee.auto-wallpaper` plugin, it keeps cycling through those five; otherwise
`rosary-daily` advances through them itself every 30 minutes. The tools also
install an Omarchy `theme-set` hook and a `post-boot` hook, so switching back
to Rosary or rebooting always lands on the right set.

The traditional weekday order is:

| Day | Mysteries |
| --- | --- |
| Sunday | Glorious |
| Monday | Joyful |
| Tuesday | Sorrowful |
| Wednesday | Glorious |
| Thursday | Luminous |
| Friday | Sorrowful |
| Saturday | Joyful |

### Optional tools

The companion repository holds everything that runs:

- the daily rotation (`rosary-daily`), timer and Omarchy hooks
- the installer that applies the XCursor theme
- the terminal rice: Starship prompt, fastfetch crucifix logo, lazygit colours,
  eza and fzf colours, and a login chime
- the artwork builders and the original scans they read from

```sh
git clone https://github.com/whelanh/omarchy-rosary-tools.git
cd omarchy-rosary-tools
./install.sh                 # theme (if needed), cursors, rice, daily rotation
./install.sh --all           # ...plus the boot splash (sudo)
```

It is optional. The theme is complete without it.
See [the tools README](https://github.com/whelanh/omarchy-rosary-tools) for the
flags, the daily commands, uninstalling and rebuilding the artwork.

## Paintings

| Set | Mystery | Scripture |
| --- | --- | --- |
| Joyful | The Annunciation | Luke 1:26–38 |
| Joyful | The Visitation | Luke 1:39–56 |
| Joyful | The Nativity | Luke 2:1–20 |
| Joyful | The Presentation | Luke 2:22–38 |
| Joyful | The Finding in the Temple | Luke 2:41–52 |
| Sorrowful | The Agony in the Garden | Matthew 26:36–46 |
| Sorrowful | The Scourging at the Pillar | John 19:1 |
| Sorrowful | The Crowning with Thorns | Matthew 27:27–31 |
| Sorrowful | The Carrying of the Cross | Luke 23:26–32 |
| Sorrowful | The Crucifixion | John 19:17–30 |
| Glorious | The Resurrection | Matthew 28:1–10 |
| Glorious | The Ascension | Acts 1:6–11 |
| Glorious | The Descent of the Holy Spirit | Acts 2:1–13 |
| Glorious | The Assumption | Revelation 12:1 |
| Glorious | The Coronation of Mary | Revelation 12:1 |
| Luminous | The Baptism in the Jordan | Matthew 3:13–17 |
| Luminous | The Wedding at Cana | John 2:1–12 |
| Luminous | The Proclamation of the Kingdom | Mark 1:14–15 |
| Luminous | The Transfiguration | Matthew 17:1–9 |
| Luminous | The Institution of the Eucharist | Luke 22:14–20 |

The underlying paintings are public domain. Nineteen image files were
downloaded from **The Free Catholic Gallery** ([sdcason.com](https://sdcason.com/)),
whose free images are licensed **CC BY 4.0**; *The Finding in the Temple* came
from the open-access collection of **The Metropolitan Museum of Art**. The
required attribution, per-painting source links and a note on the changes made
are in [CREDITS.md](CREDITS.md). Only cropping, colour adjustment, framing and
captioning were applied; no painting was repainted or generated. Scripture
references follow the usual Rosary convention.

## License

The cursor drawings, badge and the framed/captioned wallpaper treatment:
MIT (see [`LICENSE`](LICENSE)).

The paintings in `backgrounds/` come from **The Free Catholic Gallery** at
[sdcason.com](https://sdcason.com/) by **Shalone Cason**, licensed
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), except
*Christ among the Doctors*, which is from The Metropolitan Museum of Art's
open-access collection. Attribution, per-image source links and the changes
made are in [`CREDITS.md`](CREDITS.md). The underlying works are public domain.

## Companion plugin

For the daily readings, the Catechism, prayers, the Liturgy of the Hours and the
saint of the day, see **[Catholic Reference](https://github.com/whelanh/omarchy-catholic-reference)**,
a Chi-Rho bar widget listed on the official Omarchy plugin site:
<https://plugins.omarchy.org/plugin.html?id=io.github.whelanh.catholic-reference>.
