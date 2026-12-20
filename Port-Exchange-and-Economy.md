# Port Exchange and Economy

[View interactive Economy & Trade Goods](https://lexovian.github.io/Currents-of-Trade/#Economy)

## Port Exchange (`currents_of_trade:port_exchange`)
Crafted with Gold Ingots, Book, Planks, Barrel, and a Doubloon (and found naturally in every Village Wharf market). Automatically links to the nearest **Anchor Point** within 16 blocks, opening a **3-Tab Maritime Exchange**:

1. **Buy Exports:** Buy regional commodities & crates unlocked by Harbor Level (Lv.1–5). Each item has a **Daily Export Stock** (`4 + 2 × Harbor Level`, `+4` with Guild Depot) that refreshes each Minecraft day. Purchased items are stamped with their origin port coordinates.
2. **Sell Cargo:** Lists every trade good & crate in your inventory with live price breakdowns (`Sell` or `Sell All Cargo`):
   * **Dynamic Supply & Demand:** Flooding one harbor lowers prices down to **-30%**; unserved goods rise up to **+25%** shortage bonus (recovers daily).
   * **Long-Haul Distance Bonus:** Goods sold far from their origin port earn **+10% (500m+)**, **+20% (1500m+)**, or **+30% (3000m+)**.
   * **Balanced Profit/Loss Guardrails:** Modifiers stack additively (clamped `[-30%, +75%]`). High-demand regions always guarantee **`1.15x – 2.60x`** of buy cost; neutral regions pay **`0.85x – 1.55x`**; home export regions pay **`0.70x – 0.85x`**.
3. **Treasury & Insurance:**
   * **Harbor Treasury:** Deposit/withdraw Doubloons (`+1/+16/All`, `-1/-16/-64`). Exchange purchases automatically fall back to Treasury funds if your pockets run short.
   * **Daily Port Tariffs:** Harbors passively accrue customs revenue every Minecraft day (`4 × Level` Dbl/day, boosted by Free Port/Guild Depot) collectible into the Treasury.
   * **Voyage Cargo Insurance:** Pay **12 Doubloons** for 2 Minecraft days of coverage. If hostile Corsairs sink your vessel, **60%** of lost cargo value (`24 – 120 Dbl`) is refunded into your home Harbor Treasury.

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
