In order to prevent players from being compensated for dismantling a block placed by a player, there is the mechanic of **Placed Blocks**.<br>
This mechanic works differently than other mechanics that require a database, not via MySQL but via SQLite. SQLite is a file-based database. This ensures that a separate file is created for it on each server. There are disadvantages but also advantages why exactly this storage method was chosen for **Placed Blocks**.<br>

# Disadvantages
A theoretical disadvantage would be that this would not be cross-server. But since there is a file on every server, this can be ignored.<br>
Another would be that SQLite has a limited amount of memory it can handle. Rule of thumb is about 64 mb. In contrast, the table used is filled with few but important values.

# Advantages
The key advantage is the speed in which data can be queried. This ensures that this data can also be queried for every BlockBreakEvent and BlockPlaceEvent. This mechanic would not have been possible otherwise, as Minecraft does not allow metadata on blocks. Only on items.

# Settings
The mechanics have some setting options in the config file.<br>
Once the time cycle which can be controlled with the path **'DeleteExpirePlacedBlocks.TaskRunInMinutes'** in order to delete outdated placed blocks from the database.<br>
The path **'Do.Reward.Placing.TrackPlacedBlock'** activates or deactivates the mechanic. This means that multiple compensation for blocks can also be used if you want.<br>
Furthermore, the expiration date is calculated using **'Do.Reward.Placing.PlacedBlockExpirationDate'**. The default setting is one year.<br>
With **'Do.Reward.Placing.IfBlockIsManuallyPlacedBefore_RewardItByBreaking'** you can still have the players rewarded, even if it was a placed block.