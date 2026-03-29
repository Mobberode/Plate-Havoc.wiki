# Formats
Plate Havoc has custom-made formats, used for various systems in the game. It is preferred that these formats are added upon by using the `#plate_havoc:cache` function tag.

## Events
Events are the core part of the game, running various different actions.
- `id` | String. Identifier of the event. Required and only one can exist.
- `data` | Compound. Contains important data that the game will use. Required.
  - `<type_specific>` | String. Type specific data used when a specific gametype is being played. Use `global` as the type name to make the data universal across gametypes.
    - `intensity` | Compund. Contains `min` and `max`
      - `min` | Double. Intensity value required for the event to be able to happen. Optional.
      - `max` | Double. Intensity value that the event will no longer happen when reached. Optional.
    - `function` | String. Runs the specified `.mcfunction` file. Required.
- `console_only` | Boolean. If the event can only run via the console. False by default.
- `metadata` | Compound. Holds data. Optional.

## Gametypes
Gametypes can customize how the game is played.
- `id` | String. Identifier of the gametype. Required and only one can exist.
- `function` | String. Runs the specified `.mcfunction` file. Required.
- `leaderboard` | Compound. Contains leaderboard data.
   - `status` | Boolean. If leaderboard functionality should be enabled. False by default.
- `players` | Compound. Contains `min` and `max`
   - `min` | Integer. Minimum requirement. Optional.
   - `max` | Integer. Maximum limit. Optional.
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
       - `scale` | Float, value to scale by.
       - `retain_cost` Boolean, if the cost value should be kept across multiple cycles. False by default.
       - `current_price` Double, internal price (not meant to be set) Tracked for `retain_cost`
     - `remove_cards` Boolean, if rerolling should remove the current options from the pool. False by default.
   - `slots` | Compound.
     - `base` | Integer. Amount of card slots. Defaults to 3.
     - `modifiable` | Boolean. Can the number of card slots be modified? Defaults to `true`
   - `voting` | Compound
      - `mode` | String. What system will be used. `votes` is the default if nothing is present.
         - `mode:votes` | Standard voting requirements.
         - `mode:timed` | Legacy system before voting changes. The card with the most votes gets selected. (Random if multiple cards have the highest votes.)
      - `behaviour` | Compound.
        - `behaviour.votes` | Compound.
          - `requirement_percentage` | Integer. Ranges from 0 to 100 Defaults to 50
          - `rounding` | String. If voting requirement should be rounded up, down or not be rounded
            - `rounding:up` | Rounds up the voting requirement.
            - `rounding:down` | Rounds down the voting requirement.
            - `rounding:nothing` | Does not round the voting requirement.
          - `functions` | Compound. Contains functions that the mode can use.
        - `behaviour.timed` | Compound.
          - `time` | Integer. Number of seconds that players will have to vote. Requires the mode to be `timed`
          - `functions` | Compound. Contains functions that the mode can use.
- `colour` | String. Uses SNBT colours. Required.
- `name` | List / Compound. SNBT text. Required.
- `metadata` | Compound. Holds data. Optional.

## Cards
Cards are a part of Card Types that run different functions with different properties tied.
- `id` | String. Identifier of the card. Required and only one can exist
- `name` | String. Visual name of the card. Required.
- `type` | String. Linked to Card Types. Optional.
- `exclusive` | List. Excludes all listed card IDs from the pool if selected. Optional.
- `requirement` | List/Compound. Contains data that can contain the following:
  - `type` | String. Common across all types. Required.
    - `type:cycle`
      - `cycle` | Integer.
    - `type:card`
      - `needed` | List/Compound. Contains ids and counts.
        - `id` | String. Points to a card.
        - `count` | Integer. Level of specified card.
    - `type:intensity`
      - `intensity` | Double. Value that the current intensity has to pass.
      - `event` | String. Points to an event. If present, will override `intensity`
    - `type:custom`
      - `function` | String. Points to a function.
- `cost` | Double. Cyclathron cost required to select the card. Optional.
- `reward` | Double. Cyclathron reward upon selecting the card. Optional
- `description` | String/Compound. SNBT. Required.
- `on_select` | Compound. Optional.
  - `functions` | Compound. Runs a specific function based on what happens. Optional.
    - `type` | String. The type that will be triggered when a specific action linked to the type happens. Optional.
    - `function` | String. Runs the specified `.mcfunction` file. Optional.
  - `duration` | Integer. How many cycles until the card no longer is usable.
  - `left` | Integer. How many times the card can be selected before running out.
  - `max` | Integer. Max count till card becomes unavailable.
- `metadata` | Compound. Holds data. Optional.

## Extensions
- Game Events:
  - `plate_havoc:cache`
  - `plate_havoc:game.start`
  - `plate_havoc:on.action`
  - `plate_havoc:game.loop`
- Data format:
  - `id` | String.
  - `function` | String. Function to run when active.
  - `meta` | Compound. Contains data used for visuals inside of the Extensions Manager. Optional.
    - `name` | String. Replaced by `id` if omitted.
    - `version` | String. What version the extension is on.
    - `authors` | String. Credits.
    - `links` | List of URLs.
      - `text` | String.
      - `url` | String that points to an URL.
    - `dependencies` | List. Contains strings of IDs.
    - `license` | String. What license the extension is under.
    - `description` | String. Overall text about extension.