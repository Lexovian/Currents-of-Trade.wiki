# Commands and Config

[View interactive Commands & Config page](https://lexovian.github.io/Currents-of-Trade/#Commands)

## Commands
| Command | Permission | Description |
| :--- | :--- | :--- |
| `/cot corsair <sloop|brig|galleon>` | OP Level 2 | Spawns a crewed Corsair vessel in nearby open water |
| `/cot event <event_id|clear>` | OP Level 2 | Triggers a Maritime Market Event immediately or clears active events |
| `/cot harbors` | OP Level 2 | Lists registered Harbors with coordinates, climate region, level, and specialization |

## Server Config (`config/currents_of_trade-server.toml`)
| Section | Key | Default | Range |
| :--- | :--- | :--- | :--- |
| `[harbor]` | `enableAnchorTravel` | `true` | `true / false` |
| `[harbor]` | `maxVoyageDistance` | `6400` | `100 – 100000` |
| `[harbor]` | `voyageCooldownSeconds` | `60` | `0 – 3600` |
| `[harbor]` | `minHarborWaterBlocks` | `40` | `5 – 500` |
| `[harbor]` | `maxHarborTrades` | `12` | `1 – 64` |
| `[vessels]` | `fastTravelBoatSpeed` | `1.8` | `0.1 – 5.0` |
| `[vessels]` | `cargoBoatSpeed` | `0.9` | `0.1 – 5.0` |
| `[worldgen]` | `wanderingSailorCheckInterval` | `8400` | `600 – 72000` |
| `[worldgen]` | `wanderingSailorSpawnChance` | `0.35` | `0.0 – 1.0` |
| `[worldgen]` | `villageDockSpawnWeight` | `5` | `0 – 1000` |
| `[worldgen]` | `enableCorsairRaids` | `true` | `true / false` |
| `[worldgen]` | `corsairSpawnInterval` | `14400` | `1200 – 72000` |
| `[worldgen]` | `enableAutoConvoys` | `true` | `true / false` |
| `[consumables]` | `spiceSackDurationTicks` | `240` | `20 – 6000` |
| `[consumables]` | `amberVialRegenDurationTicks` | `300` | `20 – 6000` |
| `[consumables]` | `amberVialNauseaDurationTicks` | `160` | `0 – 6000` |
| `[consumables]` | `captainsPipeLuckDurationTicks` | `1200` | `20 – 24000` |
