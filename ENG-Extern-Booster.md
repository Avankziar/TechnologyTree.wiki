# Introduction
External boosters are boosters that can be executed by the TT plugin and by command, which have a multiplier effect on the activity remuneration.<br>
External boosters can also be seen as additions to each other if they aim at the same activity and the same reward. For a booster with 50% (aka 0.5) and one with 20% (aka 0.2), the result is:<br>
0.5 + 0.2 = 0.7 or in other words 70%. That would be the equivalent of 70% more. In a formula it would be: 5 * (1 + (0.5 + 0.2)) = 8.5

# Creation
External boosters are created by a command. This command can also be executed via console.
The following values are required:
* Name of the booster => The name of the booster is purely informational. This does not have to be unique, because each booster is identified by the ID assigned in the database.
* [[EventType|ENG-How-to-EventType]] => Activity where the booster influences the remuneration. (All remuneration is meant, but not the rewards). The remuneration can be controlled again with the [[SwitchMode|GER-SwitchMode]]. You can write several in a row with a comma (without spaces after it to the next EventType) to address several activities.
* [[PlayerAssociatedType|ENG-How-to-PlayerAssociatedType]] => Determines which players it will be used for later.
* RewardType => Determines which reward is affected. Possible options are **DROPS, TECHNOLOGYTREE_EXP, VANILLA_EXP, MONEY, COMMAND**. You can write several in a row with a comma (without spaces after it to the next reward type) to address multiple rewards. **Drops** are intended for normal and silktouch drops.
* Factor => A floating point number (double) value is expected here, in other words e.g. **0.2 or 1.9** etc. The factor must always be a positive number!
* Time format => The time format can either be a -1 for a permanent booster or you can specify the format **'0d-0H-0m'**. The number 0 can be exchanged for any integer. E.g. **11 or 429**. However, it would make sense if the hour and minute were limited to the usual limits of 24 hours and 60 minutes. The plugin can also interpret larger numbers, but this is a loss for readability.
* Player/Group/Permission => The argument is actually optional and is only required if previous decisions require a specification.
* * Player => The player name is required if **SOLO** was selected for the PlayerAssociatedType. Because now the plugin expects which specific player will receive the booster.
* * Group => The group name is required if **GROUP** was selected for the PlayerAssocicatedType. Because now the plugin expects which group of players will receive this booster.
* * Permission => If **GLOBAL** has been selected for the PlayerAssociatedType, a permission can be specified, but does not have to be. Specifying a permission ensures that only those players who have the permission will receive this booster.
* Connected player => The player who caused the booster to be created. This can be an admin or a player who, for example, triggered this through a game success/shop purchase etc. But be careful! If it is a GLOBAL external booster, a placeholder permission must still be inserted! If all players still want to be rewarded by the booster, it is recommended to assign a placeholder permission at the lowest permission rank and then use it.

Once everything has been entered, the favored players who are also online will be notified.

# Removal of external boosters
If you want to delete an external booster in the worst case scenario, you can do this using a command. There is also a list command, which also has a click command, which makes deleting easier.

Normally, external boosters, if they are temporary, are deleted by a task running in the background after they have expired. To do this, **'Do.DeleteExpireExternBooster.isMainServer'** must be set to **'True'** in the config. The cycle when the check should be carried out can also be defined using the config path **'Do.DeleteExpireExternBooster.TaskRunInMinutes'**. Standard is 5 minutes.<br>
If an external booster has been deleted, whether manually or via a task, we will now look at which player is affected and tag them accordingly so that the compensation is recalibrated. (This also happens across servers!)