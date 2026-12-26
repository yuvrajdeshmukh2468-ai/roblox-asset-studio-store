# Roblox Asset Studio — Storefront

Static landing page showcasing 8 sub-$3 game dev packs, kits, and samples for **Roblox Studio**, **Godot 4**, **Unity**, and **Blender** creators.

## Catalog (8 Listings)

| Pack | Price | Gumroad | itch.io |
| --- | --- | --- | --- |
| Roblox Simulator & Tycoon Core Starter Kit | $2.49 Solo / $3.00 Commercial | https://yuvraj880.gumroad.com/l/qsicsv | https://skullcrushed.itch.io/roblox-simulator-tycoon-core-starter-kit |
| Low-Poly Fantasy & RPG Props Pack (20 Models) | $0.99 Indie / $1.99 Commercial | https://yuvraj880.gumroad.com/l/zimff | https://skullcrushed.itch.io/low-poly-fantasy-rpg-props-pack |
| Low-Poly Fantasy Props — Free 3-Prop Sample | Free | https://yuvraj880.gumroad.com/l/vrercx | https://skullcrushed.itch.io/low-poly-fantasy-props-free-3-prop-sample |
| Pixel RPG UI & Icon Pack | $0.99 | https://yuvraj880.gumroad.com/l/wjatkn | https://skullcrushed.itch.io/pixel-rpg-ui-icon-pack |
| Retro SFX Arcade Pack (52 WAVs) | $0.99 | https://yuvraj880.gumroad.com/l/oxhprz | https://skullcrushed.itch.io/retro-sfx-arcade-pack |
| Roblox Pet & Egg Hatching Kit | $2.49 Solo / $3.00 Commercial | https://yuvraj880.gumroad.com/l/ypeguu | https://skullcrushed.itch.io/roblox-pet-hatching-inventory-kit |
| Godot 4 & Unity Juicy FX Pack | $1.99 | https://yuvraj880.gumroad.com/l/wwjds | https://skullcrushed.itch.io/juicy-fx-pack-godot-4-unity |
| Creator Bundle — Kit + 20 Fantasy Props | $3.00 | https://yuvraj880.gumroad.com/l/faergb | https://skullcrushed.itch.io/creator-bundle-simulator-kit-20-props |

## Free GitHub Pages Deploy (3 Steps)

1. Initialize Git and commit the storefront files:
   ```bash
   git init -b main && git add . && git commit -m "feat: initial storefront"
   ```
2. Create an empty public GitHub repo (for example `roblox-asset-studio`), add it as `origin`, and push:
   ```bash
   git remote add origin https://github.com/<your-username>/<repo-name>.git && git push -u origin main
   ```
3. In the GitHub repo, open **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**, and the included workflow (`.github/workflows/deploy-pages.yml`) will automatically publish the site.

## Structure

- `index.html` — Static storefront page
- `styles.css` — Responsive stylesheet
- `assets/` — Cover images and live playtest preview
- `robots.txt` — Search crawler rules
- `.github/workflows/deploy-pages.yml` — Automated GitHub Pages deployment
