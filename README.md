# Retro 98 (retro-98-theme)

A retro 90s desktop look for Orca, made for developers: silver panels with navy highlights, a
teal night variant, a classic blue-editor variant, a black retro terminal and pixel-art file icons.

This is a data-only plugin (themes, terminal themes, icon themes): it runs no code and needs no approval.

![Retro 98 Night](images/night_theme.png)

## What is included

| Kind | Name | Notes |
|---|---|---|
| App theme | Retro 98 | Light: silver panels, navy highlights and active tab, black text |
| App theme | Retro 98 Night | Dark: charcoal panels, black editor, teal highlight, bright syntax colors |
| App theme | Retro 98 Blue Editor | Deep blue editor and navy panels, yellow keywords, cyan selection |
| Terminal theme | Retro 98 Console | Dark slot, black background, classic 16-color palette |
| Terminal theme | Retro 98 Console (Light slot) | Same palette for the light slot |
| Icon theme | Retro 98 Icons | Pixel file icons (TS, JS, PY, GO, RS, SH, YAML, lock, env, git, ...) and color-coded folders |

Folder colors: `src` cyan, `docs` white, `test` light green, `node_modules` green, `.git` red,
`.github` gray, `assets`/`images` pink, `dist`/`build` silver, `config` orange, `scripts` black.
Named folder icons need Orca 1.4.246 or newer.

Git status and diff colors follow the same classic palette in all three app themes.

## After installing: pick the themes

Installing does not select anything for you. Open Orca settings and choose each one:

1. **App theme**: select `Retro 98`, `Retro 98 Night` or `Retro 98 Blue Editor`.
2. **Terminal theme**: select `Retro 98 Console` (and the Light slot variant for the light slot).
3. **Icon theme**: select `Retro 98 Icons`.

The icons show in the file explorer, Source Control, tabs, Quick Open and search results.
The previous themes are not deleted; select them again in settings to go back.

Tip: set the editor and terminal font to a pixel or fixed-width bitmap-style font for a closer
match. A theme cannot set fonts.

## Limits

Orca themes only set colors. Bevelled 3D borders, title-bar gradients, square corners and the
left-menu icons cannot be done by a theme.

## Develop

```sh
orca plugin validate .
orca plugin dev load .    # load this folder into Orca
orca plugin dev reload .  # reload after edits
```

Orca names the publisher after where the plugin is installed from: the GitHub or GitLab owner of
its repository, or `local` for a folder.
