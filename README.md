# Pelican Coastal Ride Light — Antigravity Theme Plugin

A pastel Japanese watercolor coastal **Light Mode** theme for **Google Antigravity**, featuring an animated pelican cycling across the sunlit beach above the Home prompt box and along a seaside bike lane right above the Chat composer.

- Size-compliant SVG wallpapers (`home`: `367.5 KiB`, 8-frame; `chat`: `390.2 KiB`, 12-frame with seaside bike lane & boardwalk — both under Antigravity's `512 KiB` SVG limit).
- WCAG AA verified contrast ratios (`foreground / background` `14.63:1`, `primaryForeground / primary` `5.47:1`, `comment` `4.76:1`).
- Honors `prefers-reduced-motion: reduce`.

## Install

### macOS / Linux
```bash
git clone https://github.com/wantlvm-lab/antigravity-pelican-coast-light.git ~/.gemini/config/plugins/antigravity-pelican-coast-light
```

### Windows (PowerShell)
```powershell
git clone https://github.com/wantlvm-lab/antigravity-pelican-coast-light.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-pelican-coast-light"
```

### Enable
1. Open Antigravity (restart once if the new plugin does not appear immediately).
2. Open **Plugins** → **Pelican Coastal Ride (Light)** → click **Apply** on the theme card.
3. Switch anytime under **Settings > Appearance > Preset**.

### Update
```bash
git -C ~/.gemini/config/plugins/antigravity-pelican-coast-light pull
```
