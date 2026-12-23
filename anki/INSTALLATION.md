# Anki (Onigiri Plugin) — Monokai Pro

Files in this folder:

- `monokai_pro.onigiri` — ready-to-import theme archive
- `theme.json` — raw theme source (contains dark and light palettes)

## Install by copying

Run from the repo root:

```bash
cp anki/monokai_pro.onigiri ~/monokai_pro.onigiri
```

Then open the Onigiri add-on settings in Anki, choose the theme import feature, and select `monokai_pro.onigiri`.

After importing, open **Anki → Preferences → Appearance → Theme** and choose **Dark** or **Light**. Restart Anki if the UI has not updated.

## Optional: rebuild the `.onigiri` archive

`monokai_pro.onigiri` is a ZIP archive with `theme.json` at its root. To rebuild it from source:

```bash
cp anki/theme.json ~/theme.json
cd ~
zip monokai_pro.onigiri theme.json
```

If `zip` is missing: `sudo apt install zip` (Debian/Ubuntu), `sudo dnf install zip` (Fedora), or `sudo zypper in zip` (openSUSE).

## Notes

- Review buttons: Again red, Hard orange, Good green, Easy cyan. Light mode uses darker shades so labels stay readable.
- If the **Study Now** label looks faint in light mode, swap `#e16032` for `#b35130`.
