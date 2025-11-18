# Systems
These are the systems that Plate Havoc uses for gameplay.

## Biome Handler
  - `plate_havoc:custom biomes` | List, holds all biomes.
    - Example: `[{id:"plate_havoc:void",biome:"plate_havoc:void",priority:0}]`
  - Data:
      - `id` | String. Identifier of entry.
      - `biome` | String. Biome namespace.
      - `priority` | Integer. Priority value of entry.
  - Priority will choose the biome with the highest priority.
      - If the highest priority is tied, the most recent entry will be applied.
  - Functions:
      - `plate_havoc:game/misc/world/biome/run` | Apply the highest priority biome. This should always be ran.
     - `plate_havoc:game/misc/world/biome/apply` | Apply biome. requires macro input.