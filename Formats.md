# Formats
Plate Havoc has custom-made formats, used for various systems in the game. It is preferred that these formats are added upon by using the `#plate_havoc:cache` function tag.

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

## Card Types
Card Types control the properties of a type of card.
- `id` | String. Identifier of the card type. Required and only one can exist.
- `multiple_of` | Integer. When the cycle counter is a multiple of the specified value that the card type will appear.
- `attributes` | Compound. Holds data. Optional.
  - `multiple_selection` | Boolean. If multiple cards can be selected. The "Continue" button will appear if enabled. False by default. Optional.
  - `player_scaling` | Boolean. If the Cyclathron cost of cards should be scaled by the player count. False by default. Optional.
  - `rerollable` | Compound.
    - `status` | Boolean, if the current type has the ability to reroll. Rerolling is disabled if there is no value.
    - `cost` | Compound. Required else rerolling is disabled.
      - `base` | Double, the base cost of Cyclathrons. Fallbacks to 15 if there is no base cost.
      - `scale` | Boolean, if rerolling should double the reroll cost. False by default.
      - `retain_cost` Boolean, if the cost value should be kept across multiple cycles. False by default.
      - `current_price` Double, internal price (not meant to be set) Tracked for `retain_cost`
    - `remove_cards` Boolean, if rerolling should remove the current options from the pool. False by default.
- `colour` | String. Uses SNBT colours. Required.
- `name` | List / Compound. SNBT text. Required.
- `metadata` | Compound. Holds data. Optional.

## Cards
Cards are a part of Card Types that run different functions with different properties tied.
- `id` | String. Identifier of the card. Required and only one can exist
- `name` | String. Visual name of the card. Required.
- `type` | String. Linked to Card Types. Optional.
- `exclusive` | List. Excludes all listed card IDs from the pool if selected. Optional.
- `cost` | Double. Cyclathron cost required to select the card. Optional.
- `reward` | Double. Cyclathron reward upon selecting the card. Optional
- `body` | Compound. SNBT text. Required.
- `action` | Compound. SNBT text. Required.
- `on_select` | Compound. Optional.
  - `functions` | Compound. Runs a specific function based on what happens. Optional.
    - `type` | String. The type that will be triggered when a specific action linked to the type happens. Optional.
    - `function` | String. Runs the specified `.mcfunction` file. Optional.
  - `duration` | Integer. How many cycles until the card no longer is usable.
  - `left` | Integer. How many times the card can be selected before running out.
- `metadata` | Compound. Holds data. Optional.