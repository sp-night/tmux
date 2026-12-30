<p align="center">
  <a href="https://sp-night.github.io">
    <img src="https://raw.githubusercontent.com/sp-night/sp-night.github.io/main/public/logo-noite.svg" width="120" alt="SP Night — the Pico do Jaraguá at dusk, aviation beacon lit, the city's lights at the foot of the range">
  </a>
</p>

<h1 align="center">SP Night for <a href="https://github.com/tmux/tmux">Tmux</a></h1>

<p align="center">
  <strong>The sodium lamp turns the whole city this colour.</strong><br>
  A dark colour scheme with São Paulo as its reference — the sodium street lamp,<br>
  exposed concrete, the free span of the MASP, the drizzle before the rain.
</p>

<p align="center">
  <a href="https://sp-night.github.io"><strong>sp-night.github.io</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/palette">palette</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/spec">spec</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/ports">ports</a>
</p>

---

## The flavours

All three are dark, by decision. The previews below are synthetic — drawn from the
palette itself, so they can never drift from what you install.

### Noite Paulista — `sp_night_noite.conf`

The city at 3am. Blue-violet dark, the sodium lamp burning warm on top.

![Tmux themed with SP Night Noite Paulista](assets/preview-noite.svg)

### Garoa — `sp_night_garoa.conf`

The same window, seen through the drizzle. Flat grey — the garoa does not cool
the city down, it washes it out.

![Tmux themed with SP Night Garoa](assets/preview-garoa.svg)

### Pico do Jaraguá — `sp_night_jaragua.conf`

The same night, seen from the city's highest point. Near-black surfaces, with
the forest left to the accents — and the red-and-white tower lit at the summit.

![Tmux themed with SP Night Pico do Jaraguá](assets/preview-jaragua.svg)

## Install

The theme is a file of `set` lines for your `tmux.conf` to source. It sets
styles and nothing else: no plugin, no key binding, no change to what your
status line says.

Grab the flavour you want (or all three):

```sh
mkdir -p ~/.config/tmux
curl -Lo ~/.config/tmux/sp_night_noite.conf \
  https://raw.githubusercontent.com/sp-night/tmux/main/themes/sp_night_noite.conf
```

Source it at the end of `~/.config/tmux/tmux.conf`, or `~/.tmux.conf`:

```tmux
source-file ~/.config/tmux/sp_night_noite.conf
```

And reload:

```sh
tmux source-file ~/.config/tmux/tmux.conf
```

> [!NOTE]
> The colours are 24-bit. If they look rounded off, tell tmux your terminal can
> show them: `set -as terminal-features ",*:RGB"`. Options your version of tmux
> does not have are skipped.

## What gets themed

| tmux option | Role | Meaning |
|---|---|---|
| `status-style` | `ui.fg_dim` / `ui.panel` | the status line is a slab of exposed concrete |
| `status-left-style` / `window-status-current-style` | `ui.accent` | the session and the current window, in *sódio* |
| `window-status-activity-style` / `-bell-style` | `diagnostic.info` / `diagnostic.warn` | something moved, or something is asking for you |
| `pane-border-style` / `pane-active-border-style` | `ui.border` / `ui.border_active` | *fiação* everywhere, and the lamp over the active pane |
| `mode-style` | `ui.fg_bright` / `ui.selection` | copy mode selects in *vidro* |
| `copy-mode-match-style` / `-current-match-style` | `ui.match` / `ui.accent` | every hit in *táxi*, the one under the cursor in *sódio* |
| `message-style` / `message-command-style` | `ui.fg_bright` / `ui.accent_alt` | the prompt, and the prompt in command mode |
| `menu-*` / `popup-*` | `ui.float` / `ui.border` | anything floating drops into the *vão* |

No hex in this repo was picked by hand. Every value comes from the
[SP Night palette](https://sp-night.github.io/palette) through its role layer,
both published as data:
[`palette.json`](https://sp-night.github.io/palette.json) and
[`roles.json`](https://sp-night.github.io/roles.json). The contrast floors those
colours have to clear are [written down in the spec](https://sp-night.github.io/spec)
and enforced in CI.

## The mapping

[`tmux.conf.tmpl`](tmux.conf.tmpl) is the full record of which tmux option means which
role — the table above in complete form. The files in
[`themes/`](themes) are what it resolves to, one per flavour.

You never need it to use the theme: the shipped files are plain text and final.
It is here so the mapping survives, and so a retuned palette can be rolled
through this port without anyone re-deciding which pane is active.

## License

[MIT](LICENSE)
