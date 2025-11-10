# Formats
Plate Havoc has custom-made formats, used for various systems in the game. 

## Events
Events are the core part of the game, running various different actions.
- `id` | String. Identifier of the event. Required and only one can exist.
- `data` | Compound. Contains important data that the game will use. Required.
  - `<type_specific>` | String. Type specific data used when a specific gametype is being played. Use `global` as the type name to make the data universal across gametypes.
    - `intensity` | Double. Minimum intensity required for the event to happen. Optional.
    - `function` | String. Runs the specified `.mcfunction` file. Required.
- `console_only` | Boolean. If the event can only run via the console. False by default.
- `metadata` | Compound. Holds data. Optional.

## Gametypes
Gametypes can customize how the game is played.
- `id` | String. Identifier of the gametype. Required and only one can exist.
- `function` | String. Runs the specified `.mcfunction` file. Required.
- `leaderboard` | Compound. Contains leaderboard data.
  - `status` | Boolean. If leaderboard functionality should be enabled. False by default.
- `players` | Compound. Depending on the player count should the gametype be able to get selected by the game.
  - `single` | Boolean. Is gametype playable on singleplayer? False by default.
  - `multi` | Boolean. Is gametype playable on multiplayer? False by default.
- `console_only` | Boolean. If the gametype can only run via the console. False by default.
- `metadata` | Compound. Holds data. Optional.

## Modifiers
Modifiers are randomly occurring when a game starts. The gametype may disable the functionality.
- `id` | String. Identifier of the modifier. Required and only one can exist.
- `description` | List. SNBT text.
- `function` | String. Runs the specified `.mcfunction` file. Required.
- `metadata` | Compound. Holds data. Optional.

##