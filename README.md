# Beyblade X Blader Hub

A standalone, client-side web app for building Beyblade X combos, managing your parts collection, assembling legal decks, checking World GP tournament appearances, and simulating head-to-head matchups.

## Features

- **Combo Maker (Hybrid Physics + AWWC Meta Engine):** Scores combos out of 100 anchored at `WizardRod 1-60 Hexa = 99.0`, with dedicated sections for **BX / UX**, **UX Infinite**, **CX Blades**, and **CX Infinite** (including Over Blades like `Weight`). Enforces part legality such as `ClockMirage` Simple Ratchets only and ratchet-integrated part locks (`UX Infinite` / `Op`). Confirmed late-2026 unweighted parts display `TBD`.
- **Deck Maker:** Adjustable deck cap from `1` to `60` (default `3`), **Use Only Collection Parts** toggle, **Allow Multiple / Duplicate Parts** toggle, live part-conflict detection, and **Auto-Fill Best Legal Deck**.
- **My Collection:** Parts-only inventory tracker with quantity controls, presets, and automatic `localStorage` persistence in your browser.
- **World GP Appearances:** Verified decks and launch telemetry from GP Final 2026 (Bangkok), GP 2026 Tokyo Final, World Championship 2025, and SpaWorld Cup G2 2026.
- **Battle Sim:** 3-Win-Condition (Burst / KO / Spin) head-to-head matchup simulator.
- **Real Part Photos + Procedural Fallback:** Loads real Beyblade X part photos via CDN with automatic fallback to procedural PNG icons and a header toggle to switch modes anytime.

## Deploying to GitHub Pages

1. Push or upload these files to the root of your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, then click **Save**.
4. Your live site will publish at `https://<your-username>.github.io/<your-repo-name>/`.

## Backup

- `backups/beyblade_x_hub_procedural.html` contains the standalone procedural-PNG version if you ever want to roll back.

## Credits

- Real part photo archive loaded via [`JGutierrezG/beyblade-x-parts`](https://github.com/JGutierrezG/beyblade-x-parts) (sourced from Beyblade Wiki, CC BY-SA).
- Beyblade X and all part names/designs are trademarks of Takara Tomy / Hasbro.
