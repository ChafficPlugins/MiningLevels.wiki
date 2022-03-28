## Options
### levelup_sound
(since 1.1.1) The sound that plays, whenever a player levels up. Has to be one from [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html).
### max_level_xp_drops
(since 1.1.2) Decides if a player will gain xp even though he has reached the highest level. Can be `true` or `false`.
### level_with_player_placed_blocks
(since 1.1.2) Decides if a player can earn xp by breaking blocks he or another player has placed. Can be `true` or `false`.
### language
(since 1.1.2) Sets the language of the plugin. Currently, it can only be set to `CUSTOM`

## Default
```Yaml
levelup_sound: ENTITY_PLAYER_LEVELUP
max_level_xp_drops: false
level_with_player_placed_blocks: false
language: CUSTOM
```