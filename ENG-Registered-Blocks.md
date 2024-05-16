Registered Blocks is a method of determining which player has done something with which block.<br>
The following blocks are registered:
* Brewing stand
* Campfire
* Ovens
* Melting furnaces
* Smoking ovens

The maximum number of blocks a player is allowed to register can be determined using one permission, which is recorded in the commands.yml file. If he has reached the limit and clicks on a new block to interact with it, access will be denied.<br>
If an already registered block is mined (if you are allowed to mine something, DO NOT check the plugin!), the entry will be removed and you can register a new one.

# Settings
Through the config file path **'Gamerule.UseVanilla.AccessTo.XXX'** (XXX can be exchanged for the registerable blocks) you can always access the blocks with the value **'true'**, but the Block NOT registered!<br>
**'Do.Block.OverrideAlreadyRegisteredBlocks'** with the value **'true'** allows registered blocks to be overwritten by other players.