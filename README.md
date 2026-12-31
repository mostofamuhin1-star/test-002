# Dimension Mob Spawners (NeoForge 1.21.1)

A Minecraft mod for **NeoForge 1.21.1 (Java 21)** adding three redstone-controlled spawner blocks that pull mobs from **every biome in the current dimension** simultaneously:

- **Mob Spawner Normal** (`dimmobspawners:mob_spawner_normal`) — Vanilla (`minecraft:`) mobs only
- **Mob Spawner Custom** (`dimmobspawners:mob_spawner_custom`) — Modded (non-`minecraft:`) mobs only
- **Mob Spawner All** (`dimmobspawners:mob_spawner_all`) — Both vanilla and modded mobs

## Quick Build
1. Place this folder inside a NeoForge 1.21.1 MDK workspace (or copy `gradlew`, `gradlew.bat`, and `gradle/` from the official NeoForge 1.21.1 MDK).
2. Run:
   ```bash
   ./gradlew build
   ```
3. The compiled JAR will be in `build/libs/dimmobspawners-1.0.0.jar`.

## Server Config
Located at `config/dimmobspawners-common.toml`:
- `maxSpawnSize` (default `10`, range `1–32`)
- `minSpawnDelayTicks` (default `20`)
- `defaultSpawnDelayTicks` (default `20`)
- `warmupTicks` (default `100` = 5 seconds after clicking **Done**)
- `defaultMobsPerWave` (default `2`)
- `maxMobsPerWave` (default `8`)
- `maxNearbyMobs` (default `32`)
