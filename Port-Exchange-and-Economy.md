# Market Stalls, Customs & Economy

[View interactive Economy & Trade Goods](https://lexovian.github.io/Currents-of-Trade/#Economy)

## Market Stalls (Daily Rotating Trade Pools)
Commodity trading is split across **3 specialized Market Stalls**, each linking to the nearest **Anchor Point** within 16 blocks:
* **Spice & Provisions Stall (`currents_of_trade:spice_stall`):** 17 goods — spices, teas, aromatics, resins, and provision crates (`Fish`, `Salt`, `Spice`, `Cocoa`, `Sugar`).
* **Textile & Luxury Stall (`currents_of_trade:luxury_stall`):** 10 goods — silks, velvets, dyes, pelts, porcelain, Venetian glass, and `Wool Bale`.
* **Relics & Curios Stall (`currents_of_trade:relic_stall`):** 12 goods — fossils, carvings, gems, Damascus steel, and royal ocean relics.

Each stall rolls a fresh daily board at dawn:
1. **Today's Stock (Buy):** **5–9 rotating goods** scaling with Harbor Level (Lv.1: 5, Lv.2: 6, Lv.3: 7, Lv.4: 8, Lv.5: 9 — prioritizing local exports at base price, followed by neutral transit stock and rare imported lots), each with a **Daily Export Stock** (`4 + 2 × Level`, `+4` with Guild Depot). Purchased goods are stamped with origin coordinates for Long-Haul bonuses (and same-port return protection).
2. **Wanted & Sell:** **5 rotating high-demand foreign requests** (**#1 is the `★ Daily Spotlight` paying +15%**), plus clearance selling for any other goods in your inventory matching that stall's category.
   * **Dynamic Supply & Demand:** `-30%` (saturated) to `+25%` (shortage), recovering each day.
   * **Long-Haul Distance Bonus:** `+10%` (500m+), `+20%` (1500m+), `+30%` (3000m+).
   * **Balanced Guardrails:** Modifiers stack additively (clamped `[-30%, +75%]`). High-demand regions guarantee `1.15x – 2.60x` of buy cost; neutral `0.85x – 1.55x`; home export `0.70x – 0.85x`.

## Harbor Customs House (`currents_of_trade:harbor_customs_house`)
Dedicated Harbor finance counter linking to the nearest Anchor Point:
* **Harbor Treasury:** Deposit/withdraw Doubloons (`+1/+16/All`, `-1/-16/-64`). Market Stall purchases automatically fall back to Treasury funds when needed.
* **Daily Port Tariffs:** Valid harbors (linked to a valid Anchor Point) accrue passive customs revenue every Minecraft day (`4 × Level` Dbl/day, boosted by Free Port/Guild Depot, capped at `16 × Level` Dbl — turns orange with a *Limit reached!* notice at cap) collectible into the Treasury. Breaking an Anchor Point or standalone Customs House safely drops all stored Treasury Doubloons.
* **Voyage Cargo Insurance:** Pay **12 Doubloons** for 40 minutes (2 in-game days of monotonic `gameTime` — unaffected by sleeping) of coverage. If hostile Corsairs sink your ship, **60%** of lost cargo value (`24 – 120 Dbl`) is refunded into your home Harbor Treasury (or directly to your inventory if the harbor was removed).

## 4 Climate Trade Regions
| Region | Biomes | Local Exports | High Demand |
| :--- | :--- | :--- | :--- |
| **Arid** | Desert, Badlands, Savanna, Warm Ocean | Salt, Spices, Silk, Saffron, Damascus Steel, Frankincense, Indigo, Myrrh, Lapis Scarab, Turquoise Amulet | Amber, Ivory, Porcelain, Tea, Fish |
| **Cold** | Taiga, Snowy Plains, Frozen Ocean, Ice Spikes | Fish Crate, Amber Vial, Ammonite Fossil, Narwhal Ivory, Ermine Pelt, Scrimshaw, Ambergris, Malachite Box | Spices, Saffron, Silk, Tea, Vanilla, Cacao |
| **Tropical** | Jungle, Bamboo Jungle, Mangrove, Lukewarm Ocean | Cocoa, Vanilla, Sandalwood, Cacao Elixir, Jade Figurine, Dragon's Blood, Cinnamon, Cloves, Ebony Carving, Red Coral | Porcelain, Velvet, Tyrian Purple, Salt, Wool |
| **Temperate** | Plains, Forest, Birch/Dark Forest, Meadow, River, Ocean | Wool Bale, Tea Brick, Fine Porcelain, Luminous Pearl, Tyrian Purple, Velvet, Venetian Glass, Silver Goblet | Spices, Sandalwood, Frankincense, Ivory, Ebony |

## 6 Global Market Events (Rotate every 3 Minecraft Days)
* **Steady Seas (`calm_seas`):** Baseline prices across all four regions.
* **Northern Spice Shortage (`spice_shortage`):** +50% on Spices, Cinnamon, Saffron, Myrrh, Cloves & Ambergris in Cold/Temperate ports.
* **Luxury Silk & Porcelain Boom (`silk_porcelain_boom`):** +45% on Silk, Porcelain, Velvet, Glass, Carvings, Goblets & Gems in Arid/Tropical ports.
* **Tea & Cacao Craze (`tea_cacao_craze`):** +50% on Tea, Vanilla, Cacao Elixir & Cocoa Crates in Cold/Temperate ports.
* **Wholesale Crate Surge (`wholesale_surge`):** +35% on all Bulk Cargo Crates & Bales worldwide.
* **Grand Livestock Festival (`livestock_festival`):** +40% on Caged Exotic Livestock deliveries worldwide.
