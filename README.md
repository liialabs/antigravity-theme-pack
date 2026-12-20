<p align="center">
  <img src="previews/logo.svg" width="80" height="80" alt="Liia Labs - Antigravity Cities Theme Pack logo" />
</p>

<h1 align="center">Liia Labs - Antigravity Cities Theme Pack</h1>

<p align="center">
  Ten atmospheric city themes (12 Dark &amp; Light presets) with animated crossfading wallpapers for <strong>Google Antigravity App</strong>.
  <br />
  Maintained by <a href="https://liialabs.com"><strong>LiiaLabs</strong></a> · Authored by <strong>Tony Alves</strong>
</p>

<p align="center">
  <img src="previews/tokyo-night-neon.png" width="760" alt="Tokyo Night Neon preview in Google Antigravity" />
</p>

Each theme pairs a WCAG AA–calibrated UI palette and 18 custom Prism syntax tokens with a seamless looping animated WebP wallpaper that smoothly crossfades across iconic city scenes on both the **Home** and **Chat** surfaces.

## Themes

| Preview | Theme | Palette | Animated Wallpaper Scenes | Wallpaper surfaces |
| :--- | :--- | :--- | :--- | :--- |
| <img src="previews/tokyo-night-neon.png" width="240" alt="Tokyo Night Neon preview" /> | **Tokyo Night Neon**<br />`Dark` | Midnight Indigo / Electric Cyan &amp; Neon Magenta | Tokyo Tower skyline, Rainbow Bridge over Tokyo Bay, and rainy neon alley. | Home + Chat (animated WebP, 3 scenes) |
| <img src="previews/rio-de-janeiro-beach-dark.png" width="240" alt="Rio de Janeiro Beach Dark preview" /> | **Rio de Janeiro Beach**<br />`Dark` | Deep Ocean Twilight / Turquoise &amp; Sunset Coral | Ipanema &amp; Morro Dois Irmãos, Copacabana Bay &amp; Sugarloaf Mountain, and Guanabara Bay &amp; Corcovado. | Home + Chat (animated WebP, 3 scenes) |
| <img src="previews/rio-de-janeiro-beach-light.png" width="240" alt="Rio de Janeiro Beach Light preview" /> | **Rio de Janeiro Beach**<br />`Light` | Warm Sand Ivory / Ocean Teal &amp; Coral | Ipanema &amp; Morro Dois Irmãos, Copacabana Bay &amp; Sugarloaf Mountain, and Guanabara Bay &amp; Corcovado. | Home + Chat (animated WebP, 3 scenes) |
| <img src="previews/sao-paulo-rainy.png" width="240" alt="São Paulo Rainy preview" /> | **São Paulo Rainy**<br />`Dark` | Wet Asphalt Charcoal / Misty Sky Blue &amp; Sodium Amber | Ponte Estaiada in night fog, rainy Avenida Paulista, and São Paulo downtown skyline (Copan) in drizzle. | Home + Chat (animated WebP, 3 scenes) |
| <img src="previews/paris-lumiere.png" width="240" alt="Paris Lumière preview" /> | **Paris Lumière**<br />`Dark` | Parisian Midnight Navy / Champagne Gold &amp; Soft Rose | Eiffel Tower &amp; Pont Alexandre III on the Seine, Louvre Glass Pyramid at night, and Haussmann rooftops toward Montmartre. | Home + Chat (animated WebP, 3 scenes) |
| <img src="previews/buenos-aires-dusk.png" width="240" alt="Buenos Aires Dusk preview" /> | **Buenos Aires Dusk**<br />`Dark` | Blue-Hour Cobalt / Cerulean &amp; Porteño Amber | Obelisco on Avenida 9 de Julio and Puente de la Mujer in Puerto Madero at blue hour. | Home + Chat (animated WebP, 2 scenes) |
| <img src="previews/new-york-times-square.png" width="240" alt="New York Times Square preview" /> | **New York Times Square**<br />`Dark` | Midnight Obsidian / Taxi Amber, Electric Cyan &amp; Neon Rose | Rainy Times Square at midnight, misty Broadway canyon, and neon-lit Manhattan intersection. | Home + Chat (animated WebP, 3 scenes) |
| <img src="previews/new-york-central-park.png" width="240" alt="New York Central Park preview" /> | **New York Central Park**<br />`Light` | Sunlit Morning Mist / Emerald Foliage &amp; Warm Limestone | Bow Bridge &amp; The Lake, The Mall / Literary Walk, and Bethesda Terrace &amp; Fountain. | Home + Chat (animated WebP, 3 scenes) |
| <img src="previews/los-angeles-sunset.png" width="240" alt="Los Angeles Sunset preview" /> | **Los Angeles Sunset**<br />`Dark` | Twilight Plum Indigo / Sunset Tangerine &amp; Rose Pink | Griffith Observatory overlooking Downtown LA, Santa Monica Pier, and a palm-lined LA boulevard at sunset. | Home + Chat (animated WebP, 3 scenes) |
| <img src="previews/kyoto-sakura-dark.png" width="240" alt="Kyoto Sakura Dark preview" /> | **Kyoto Sakura**<br />`Dark` | Cedar Temple Night / Paper Lantern Vermilion &amp; Sakura Blush | Philosopher's Path canal with cherry blossoms, traditional Gion machiya street with lanterns, and Yasaka Pagoda at spring twilight. | Home + Chat (animated WebP, 3 scenes) |
| <img src="previews/kyoto-sakura-light.png" width="240" alt="Kyoto Sakura Light preview" /> | **Kyoto Sakura**<br />`Light` | Soft Washi Paper / Cherry Blossom Pink &amp; Moss Green | Philosopher's Path canal with cherry blossoms, traditional Gion machiya street with lanterns, and Yasaka Pagoda at spring twilight. | Home + Chat (animated WebP, 3 scenes) |
| <img src="previews/mexico-city-reforma.png" width="240" alt="Mexico City Reforma preview" /> | **Mexico City Reforma**<br />`Light` | Warm Travertine / Jacaranda Purple &amp; Botanical Jade | Paseo de la Reforma blooming with jacarandas, Palacio de Bellas Artes, and Parque México in La Condesa. | Home + Chat (animated WebP, 3 scenes) |

All presets are packaged inside a single Antigravity plugin (supporting up to 32 selectable themes in `themes/`), so installing or pulling this repository gives you every theme at once.

## Install

Requires **Google Antigravity App** (desktop app).

### Option 1: Clone directly into the global plugins folder

**Linux / macOS:**
```bash
git clone https://github.com/liialabs/antigravity-theme-pack.git ~/.gemini/config/plugins/antigravity-theme-pack
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/liialabs/antigravity-theme-pack.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-theme-pack"
```

### Option 2: Install with the `agy` CLI

```bash
git clone https://github.com/liialabs/antigravity-theme-pack.git
agy plugin install ./antigravity-theme-pack
```

### Updating

Pull the latest themes and wallpaper updates anytime:

```bash
git -C ~/.gemini/config/plugins/antigravity-theme-pack pull
```

## Activate a preset

1. Open **Google Antigravity** (restart the app if it was already open and the new plugin is not listed yet).
2. Open **Customizations / Plugins** → **Liia Labs - Antigravity Cities Theme Pack** and click **Apply** on any theme card under **Themes**.
3. Switch presets or return to `Default` anytime under **Settings > Appearance > Preset**.

## Design notes

- Every wallpaper is an animated WebP (`< 4 MiB`, up to `1600×900`) using smoothstep crossfade transitions across cohesive city scenes.
- Home views render wallpapers at high opacity (`0.90–0.95`) through Antigravity's native vertical fade mask; Chat views use calibrated translucent opacity (`0.14–0.28`) so assistant prose, thinking blocks, and code fences remain effortless to read.
- All 12 presets pass **WCAG AA** contrast checks across `background`, `card`, `primary`, `codeForeground`, `link`, status tokens, and `syntax.comment`, with `18/18` custom Prism syntax tokens per preset.
- `Rio de Janeiro Beach` and `Kyoto Sakura` ship as paired Dark + Light presets sharing a single `label`.

## Validate locally

```bash
agy plugin validate --strict ~/.gemini/config/plugins/antigravity-theme-pack
```

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the full list of completed themes and upcoming city presets (Europe, Asia, Snow & Aurora, Desert, and Americas) planned toward the 32-preset plugin cap.

## Maintainer & Author

- **Author:** Tony Alves
- **Maintained by:** [LiiaLabs](https://liialabs.com)
- **Repository:** [github.com/liialabs/antigravity-theme-pack](https://github.com/liialabs/antigravity-theme-pack)
