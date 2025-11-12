# Cards
## Function Types
- `on` |
  - `on.event` | Runs when an event is run. | Context is server.
    - `on.event.message` | Runs when the event message is sent. | Context is server.
  - `on.death` | Runs when the player dies. Context is the player that died.
  - `on.last_alive` | Runs when only one player remains. Context is the player that died.
  - `on.end` | Runs when the cycle ends. Context is server.
  - `on.start` | Runs when the cycle starts. Context is server.
  - `on.clock.init` | Runs when the clock initializes. Context is clock.
    - `on.clock.spawn` | Runs when a clock finishes in spawning. Context is clock.
    - `on.clock.collect` | Runs when a clock is collected. Context is clock.
- `loop` | Loop functions. Context is server.
- `set.attribute` | Sets attributes and any functions that is tied to the players. Context is either server or player.