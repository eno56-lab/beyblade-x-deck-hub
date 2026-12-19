# Beyblade X Combo Maker

A fast, standalone web platform for building and rating Beyblade X combos across **BX**, **UX**, **UX Infinite**, **CX**, and **CX Infinite** lines, tracking your parts collection, assembling legal tournament decks, browsing verified World GP lineups, and simulating head-to-head battles.

## Features

- **Combo Maker:** 100-point competitive rating engine with live Burst Safety, Height, and Archetype analysis, automatic part legality checks (`ClockMirage` Simple Ratchets, ratchet-integrated locks), and Ratchet/Bit optimizers.
- **Deck Maker:** Build standard 3on3 decks or custom rosters up to 60 Beys with collection filtering, duplicate-part toggles, live conflict validation, and one-click auto-fill.
- **My Collection:** Parts-only inventory tracker saved locally in your browser that syncs directly with Combo Maker and Deck Maker.
- **World GP Archive:** Official tournament decks and launch telemetry from GP Final 2026 (Bangkok), GP 2026 Tokyo Final, World Championship 2025, and SpaWorld Cup G2 2026.
- **Battle Sim:** 3-Win-Condition (Burst / KO / Spin) head-to-head physics simulator with live part visuals.
- **Real Part Photos:** Automatically loads Beyblade X part photos across every view with seamless icon fallback.

## Deploying to GitHub Pages

1. Upload these files to the root of your GitHub repository.
2. Open **Settings → Pages**.
3. Set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.

## Credits

- Part photo archive loaded via [`JGutierrezG/beyblade-x-parts`](https://github.com/JGutierrezG/beyblade-x-parts) (sourced from Beyblade Wiki, CC BY-SA).
- Beyblade X is a trademark of Takara Tomy / Hasbro.
