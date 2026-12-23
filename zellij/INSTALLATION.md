# Zellij — Monokai Pro

Files in this folder:

- `monokai-pro.kdl` — dark theme (`monokai-pro`)
- `monokai-pro-light.kdl` — light theme (`monokai-pro-light`)
- `config.kdl` — optional full sample config with automatic light/dark switching

## Install by copying

Run from the repo root:

```bash
mkdir -p ~/.config/zellij/themes
cp ~/.config/zellij/config.kdl ~/.config/zellij/config.kdl.bak 2>/dev/null || true
cp zellij/monokai-pro.kdl zellij/monokai-pro-light.kdl ~/.config/zellij/themes/
```

Add these lines to `~/.config/zellij/config.kdl` so Zellij follows light/dark mode:

```kdl
theme_dark "monokai-pro"
theme_light "monokai-pro-light"
```

To force one theme, comment out those lines and use:

```kdl
theme "monokai-pro"
```

### Optional: full sample config

`zellij/config.kdl` is a complete config. Review `default_shell` and the terminal font before replacing your own:

```bash
cp zellij/config.kdl ~/.config/zellij/config.kdl
```

### Verify

```bash
zellij setup --check
zellij
```

## Notes

- Changing settings through Zellij's configuration screen can rewrite `config.kdl` and drop comments.
- ANSI `white` in the light theme is intentionally light, so white text from programs can be hard to read.
