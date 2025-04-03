This plugin adds new useful flags to be used by server owners.\
Some of them are good for lobbies, spawns, events or even minigames!

This is the list of available flags:
## `player-versions-allowed` 📛 

**Usage:** `/rg flag region-identifier player-versions-allowed `\
## `command-on-sneak` 🧎🏻‍♂️‍➡️
Run commands when player sneaks.\
Commands can be executed as console, player, player chat or message to player.

`[CONSOLE]say %username% has sneaked in a region!`\
`[PLAYER]/me My name is %username% and this is a command!`\
`[CHAT]Hello, my name is %username% and this is a message!`\
`[MESSAGE]&cThis message has been send to %username%!`\
If not specified, it will be sent as message to the player.

For multiple commands, join them using commas.

**Usage:** `/rg flag region-identifier command-on-sneak [MESSAGE]&6You sneaked in this region. You will be send to spawn!,[CONSOLE]spawn %username%`\
## `command-on-release-sneak` 🚶🏻‍♂️‍➡️
Run commands when player stops sneaking.\
Commands can be executed as console, player, player chat or message to player.

`[CONSOLE]say %username% has sneaked in a region!`\
`[PLAYER]/me My name is %username% and this is a command!`\
`[CHAT]Hello, my name is %username% and this is a message!`\
`[MESSAGE]&cThis message has been send to %username%!`\
If not specified, it will be sent as message to the player.

For multiple commands, join them using commas.

**Usage:** `/rg flag region-identifier command-on-release-sneak [MESSAGE]&6You released sneak in this region. You will be send to spawn!,[CONSOLE]spawn %username%`\

## `teleport-on-sneak` 🧎🏻‍♂️‍➡️
Teleports the player to desired location when the player sneaks.\
This is a location flag, you can use `here`

**Usage:** `/rg flag region-identifier teleport-on-sneak here`
## `teleport-on-release-sneak` 🚶🏻‍♂️‍➡️
Teleports the player to desired location when the player stops sneaking.\
This is a location flag, you can use `here`

**Usage:** `/rg flag region-identifier teleport-on-release-sneak here`
## `allow-block-place`

**Usage:** `/rg flag region-identifier allow-block-place `\
## `deny-block-place`

**Usage:** `/rg flag region-identifier deny-block-place `\
## `allow-block-break`

**Usage:** `/rg flag region-identifier allow-block-break `\
## `deny-block-break`

**Usage:** `/rg flag region-identifier deny-block-break `\
## `disable-chat`

**Usage:** `/rg flag region-identifier disable-chat `\

## `villager-trade`
Disables trade with villagers.\
This options disables 
**Usage:** `/rg flag region-identifier villager-trade `\

# Upcoming flags in future updates!
:warning: **THESE FLAGS ARE NOT AVAILABLE YET.**\

This is the list of upcoming flags to be added in future updates.\
The list might be modified, some might be removed or new can be added.

## `custom-chat-format`

**Usage:** `/rg flag region-identifier custom-chat-format `\

## `mob-fire-on-day`

**Usage:** `/rg flag region-identifier mob-fire-on-day `\
## `disable-fall-damage`

**Usage:** `/rg flag region-identifier disable-fall-damage `\
## `mob-target`

**Usage:** `/rg flag region-identifier mob-target `\
## `mob-target-until-attacked`

**Usage:** `/rg flag region-identifier mob-target-until-attacked `\
## `disable-fishing`

**Usage:** `/rg flag region-identifier disable-fishing `\
## `disable-bow`

**Usage:** `/rg flag region-identifier disable-bow `\
## `disable-crafting`

**Usage:** `/rg flag region-identifier disable-crafting `\
## `teleport-on-death`

**Usage:** `/rg flag region-identifier teleport-on-death `\
## `command-on-death`

**Usage:** `/rg flag region-identifier command-on-death `\
## `disable-enderpearl-throw`

**Usage:** `/rg flag region-identifier disable-enderpearl-throw `\
## `disable-enderpearl-teleport-from`

**Usage:** `/rg flag region-identifier disable-enderpearl-teleport-from `\
## `disable-enderpearl-teleport-to`

**Usage:** `/rg flag region-identifier disable-enderpearl-teleport-to `\
## `clear-chat-on-entry`

**Usage:** `/rg flag region-identifier clear-chat-on-entry `\
## `disable-potion-consume`

**Usage:** `/rg flag region-identifier disable-potion-consume `\
## `disable-sprint`

**Usage:** `/rg flag region-identifier disable-sprint `\
## `disable-jump`

**Usage:** `/rg flag region-identifier disable-jump `\
## `knockback` 🤾🏻‍♂️
Controls players' knockback when damaged (and probably by other causes).

`ALLOW` Knockback works as intended.\
`DENY` Removes player knockback.

**Usage:** `/rg flag region-identifier knockback deny`
