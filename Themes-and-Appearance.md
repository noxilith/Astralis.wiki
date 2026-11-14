# Themes and appearance

Open **Settings → Appearance**.

## Dark, light and accent

- **Dark** or **Light**.
- **Accent color**: pick one of the presets or **Custom** for any color. The purple everywhere in the app (buttons, highlights, bullets, checkboxes, the logo and the name) becomes that color.
- **Settings → Notes → Fill the whole width** lets text run to the window's edge instead of a reading column.

## Matugen (colors from your wallpaper)

On Linux setups that use [matugen](https://github.com/InioX/matugen) to generate a Material You palette from the wallpaper, choose **Matugen** under Appearance. Astralis follows the palette and **updates the moment the wallpaper changes**, with no restart (it watches the file twice a second).

Matugen isn't offered on phones.

### How Astralis finds the colors

It looks for a palette file in two places and uses whichever was written most recently:

1. `~/.config/astralis/matugen.json`, the output of Astralis's own matugen template (below).
2. `~/.config/shelltint/matugen-colors.json`, the full palette some wallpaper tools write when they run `matugen --json`.

(`$XDG_CONFIG_HOME` is used in place of `~/.config` when set; on Windows, `%APPDATA%`.) Under **Settings → Appearance**, the Matugen option shows which file it's following, and says so when it can't find one.

### Set up matugen's template

Create `~/.config/matugen/templates/astralis.json`:

```json
{
  "mode": "{{mode}}",
  "bg": "{{colors.surface.default.hex}}",
  "elev": "{{colors.surface_container.default.hex}}",
  "elev2": "{{colors.surface_container_high.default.hex}}",
  "hover": "{{colors.surface_container_highest.default.hex}}",
  "active": "{{colors.secondary_container.default.hex}}",
  "border": "{{colors.outline_variant.default.hex}}",
  "borderStrong": "{{colors.outline.default.hex}}",
  "text": "{{colors.on_surface.default.hex}}",
  "muted": "{{colors.on_surface_variant.default.hex}}",
  "faint": "{{colors.outline.default.hex}}",
  "accent": "{{colors.primary.default.hex}}",
  "danger": "{{colors.error.default.hex}}"
}
```

Add this to `~/.config/matugen/config.toml`:

```toml
[templates.astralis]
input_path = '~/.config/matugen/templates/astralis.json'
output_path = '~/.config/astralis/matugen.json'
```

Run matugen on your wallpaper as usual. Astralis picks up the new colors right away. (Settings → Appearance shows these same snippets with a copy button.)

If your wallpaper tool already writes a full matugen palette (the second file above), you may not need the template at all.

## Other settings

- **Settings → Writing**: turn the grammar and spelling check on or off.
- **Settings → Updates**: your version, check for updates, turn the automatic check off.
- **Settings → Devices** and **Connected drives**: see [Sync and devices](Sync-and-Devices) and [Google Drive and cloud vaults](Google-Drive-and-Cloud-Vaults).
- **Ask Astralis**: rename the assistant and give it a picture; see [Ask Astralis](Ask-Astralis).
