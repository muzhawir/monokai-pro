# opencode — Monokai Pro

Files in this folder:

- `v2/monokai-pro.json` — for opencode 2.x
- `v1/monokai-pro.json` — for opencode 1.x

The two formats are not interchangeable.

## Install by copying

Check your version first:

```bash
opencode --version
```

Run from the repo root and copy the matching file:

```bash
mkdir -p ~/.config/opencode/themes

# opencode 2.x
cp opencode/v2/monokai-pro.json ~/.config/opencode/themes/monokai-pro.json

# opencode 1.x
cp opencode/v1/monokai-pro.json ~/.config/opencode/themes/monokai-pro.json
```

### Activate on opencode 2.x

Merge this into `~/.config/opencode/cli.json`:

```json
{
  "theme": { "name": "monokai-pro" }
}
```

Add `"mode": "light"` or `"mode": "dark"` to force one mode.

### Activate on opencode 1.x

Run `/theme` inside opencode and pick `monokai-pro`, or add this to `~/.config/opencode/tui.json`:

```json
{
  "theme": "monokai-pro"
}
```

Restart opencode after installing.
