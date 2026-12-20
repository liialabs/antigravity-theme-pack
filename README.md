# Antigravity Theme Pack

A curated collection of custom UI themes for **Google Antigravity**, featuring WCAG AA–calibrated color palettes, custom Prism syntax highlighting, and smooth crossfading animated WebP wallpapers for both the **Home** and **Chat** views.

> Maintained by **[LiiaLabs](https://liialabs.com)** · Authored by **Tony Alves**

---

## Included Themes

| Theme | Mode | Highlights | Animated Wallpaper Scenes |
| :--- | :--- | :--- | :--- |
| **Tokyo Night Neon** | Dark | Deep midnight indigo (`#0d101c`), electric cyan (`#00e5ff`), neon magenta (`#ff5ca8`), and violet accents. | Tokyo Tower skyline, Rainbow Bridge over Tokyo Bay, and rainy neon alley. |
| **Rio de Janeiro Beach** | Dark & Light | Paired tropical twilight (`#0b161e`) and warm sand-ivory (`#faf7f0`) palettes with ocean turquoise, sunset gold, and coral accents. | Ipanema & Morro Dois Irmãos, Copacabana Bay & Sugarloaf Mountain, and Guanabara Bay & Corcovado. |
| **São Paulo Rainy** | Dark | Wet asphalt charcoal (`#0e1116`), misty sky-blue (`#6ec6e6`), and warm sodium-amber streetlight reflections (`#f6b352`). | Ponte Estaiada in night fog, rainy Avenida Paulista, and São Paulo downtown skyline in drizzle. |
| **Paris Lumière** | Dark | Velvet Parisian midnight navy (`#0e1019`), luminous champagne gold (`#f2c97d`), warm ivory text, and subtle rose-gold accents (`#e89bb0`). | Eiffel Tower & Pont Alexandre III on the Seine, Louvre Glass Pyramid at night, and Haussmann rooftops toward Montmartre. |
| **Buenos Aires Dusk** | Dark | Deep blue-hour cobalt (`#0b1324`), cerulean twilight (`#64b5f6`), jacaranda violet, and warm porteño amber streetlights (`#f4a261`). | Obelisco on Avenida 9 de Julio and Puente de la Mujer in Puerto Madero at blue hour. |

All themes are bundled inside a single Antigravity plugin (supporting up to 32 selectable themes in `themes/`), so installing or updating the repository gives you every theme at once.

---

## Installation

Clone this repository into your global Antigravity plugins directory:

### Linux / macOS
```bash
git clone https://github.com/liialabs/antigravity-theme-pack.git ~/.gemini/config/plugins/antigravity-theme-pack
```

### Windows (PowerShell)
```powershell
git clone https://github.com/liialabs/antigravity-theme-pack.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-theme-pack"
```

### Updating
Pull the latest themes and wallpaper updates anytime:

```bash
git -C ~/.gemini/config/plugins/antigravity-theme-pack pull
```

---

## How to Activate

1. Open **Google Antigravity** (if it was already running and the new plugin does not appear right away, restart the app).
2. Open **Customizations / Plugins** → **antigravity-theme-pack** and click **Apply** on any theme card under **Themes**.
3. You can switch between presets or revert to `Default` anytime via **Settings > Appearance > Preset**.

---

## Repository Structure

```text
antigravity-theme-pack/
├── plugin.json                         # Plugin manifest
├── README.md                           # Documentation
├── themes/                             # Theme definitions (JSONC, <= 64 KiB each, up to 32)
│   ├── buenos-aires-dusk.json
│   ├── paris-lumiere.json
│   ├── rio-de-janeiro-beach-dark.json
│   ├── rio-de-janeiro-beach-light.json
│   ├── sao-paulo-rainy.json
│   └── tokyo-night-neon.json
└── assets/                             # Animated crossfade WebP wallpapers (<= 4 MiB each)
    ├── buenos-aires-dusk-scenes.webp
    ├── paris-lumiere-scenes.webp
    ├── rio-de-janeiro-beach-scenes.webp
    ├── sao-paulo-rainy-scenes.webp
    └── tokyo-night-neon-scenes.webp
```

---

## Maintainer & Author

- **Author:** Tony Alves
- **Maintained by:** [LiiaLabs](https://liialabs.com)
- **Repository:** [github.com/liialabs/antigravity-theme-pack](https://github.com/liialabs/antigravity-theme-pack)
