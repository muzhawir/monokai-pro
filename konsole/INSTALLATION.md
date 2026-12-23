# Konsole KDE — Monokai Pro

Files in this folder:

- `MonokaiPro.colorscheme` — dark scheme
- `MonokaiProLight.colorscheme` — light scheme

## Install by copying

Run from the repo root:

```bash
mkdir -p ~/.local/share/konsole
cp konsole/MonokaiPro.colorscheme konsole/MonokaiProLight.colorscheme ~/.local/share/konsole/
```

Then open **Settings → Edit Current Profile → Appearance**, and select **Monokai Pro** or **Monokai Pro Light**.

Open a new Konsole tab or window to see the result.

## Notes

- Konsole does not switch between light and dark automatically. Create two profiles with one scheme each if you want quick switching.
- If a scheme does not appear, restart Konsole and check that the files end in `.colorscheme` and live in `~/.local/share/konsole/`.
