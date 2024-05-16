# Introduction
The SwitchMode is an additional mechanic. It can be used to divide the rewards that the technologies award (not even rewards!) so that the player has to decide which of the predefined SwitchModes he would like to use in order to receive certain rewards for activities.

# Settings
The mechanics of SwitchMode can be activated or deactivated in the config. Add **'True'** in the path **'SwitchMode.isActive'** if it should be activated.<br>
The path **'SwitchMode.ModeList'** specifies how the SwitchMode is defined.<br>
The basic definition is as follows:<br>
**'Name of SwitchMode:Rewards separated by a comma:Optional Permission'**<br>
Example:<br>
**'Money:ttexp,vanillaexp,money'**<br>
**'Vip:ttexp,vanillaexp,money,drops,cmd:here.your.permission**'

The name of the SwitchMode can only ever be one word. It cannot be interrupted by a ' ' (space). Underscores are allowed. Because the name is required when switching to SwitchMode.<br>
Possible rewards include: **ttexp, vanillaexp, money, drops & cmd**.<br>
It should be noted that **'drops'** includes normal and caution drops.<br>
The permission can be any permission. And only if the player has this permission can they access SwitchMode via command.

# Cool down
Players may be placed on a cooldown after switching their SwitchMode until they can switch back.<br>
This cooldown is stored in the config in the path **'SwitchMode.Cooldown.NormalPlayer'**.<br>
The format there **'0d-0H-0m-0s'** describes the days, hours, minutes and seconds of the cooldown.<br>
In addition to the cooldown for normal players, there is also one that is achieved with a permission for VIPs. This is declared in the config under the path **'SwitchMode.Cooldown.VIP'** and the permission can be stored **'SwitchMode.Cooldown.VIPPermission'**.

# Player join
If a new player joins, TT will try to assign a SwitchMode (if SwitchMode mechanic is activated). The first SwitchMode is used, which the player can theoretically accept themselves. Even those that have a permit. So it would be wise to design the first or first SwitchModes in the SwitchMode list in the config that would be desired for new players.

If a player comes back online but no longer has the permission associated with SwitchMode, he will be treated in the same way as a new player. Only when he joins he will be sent a message that his SwitchMode has changed, although no cooldown is set here!