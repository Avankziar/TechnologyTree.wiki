# Introduction
The Globalpoll is a mechanic for the Global Technology Tree.<br>
Other than with the [[PlayerAssociatedType|ENG-How-to-PlayerAssociatedType]] **SOLO** or **GROUP**, there must be some system how all players can decide together which technology will be unlocked in **GLOBAL** .

To make this work, a survey system is used. But the idea is that you don't necessarily have to have a say in the decision-making process in order to get certain advantages. Because as long as a player votes for a technology, a technology is taken.

# Process
The survey should only be controlled and evaluated on one server. You can use the config boolean **'Do.TechnologyPoll.ProcessPollOnMainServer'** for this purpose. If set to **'True'**, the server will evaluate the survey.

Players have certain cycles to cast their vote for a technology in the Global Technology Tree. In order for everything to be fair, costs incurred for the chosen technology must be paid in full when voting.<br>
Once the deadline has passed, the votes cast are counted and the technology with the most votes is taken. If two or more technologies have the same number of votes, the technology that received the first vote is taken.<br>
Once the technology is selected, all participants will be reimbursed for the previous cost of the selected technology. Once this happens, the costs of the chosen technology are shared among everyone.<br>
E.g. If 20 players have chosen, everyone only pays 1/20 of the price.

All participants now receive the full benefits of the selected technology.<br>
Everyone who didn't take part gets a share of the benefits. You can read what these look like in each technology file under the path **'OnlyForGlobal.ForUninvolvedPollParticipants'**.<br>
All of the following values determine in percent how much of the benefits non-participants receive. More on this below.<br>
After everything is over, all players present will receive a message and they can vote again.

# Benefits for non-participants
Please follow the link to find out what the [[Compensations|ENG-Technology#reward]] is all about.<br>
If one of the values is not in the technology file, 100.0 percent is always assumed.<br>
The following values can be set:
* RewardUnlockableInteractionsInPercent => For the UnlockableInteraction. Applies to all compensations made there. Possible from **0.0 to 100.0 percent**.
* RewardRecipesInPercent => For the recipes. Since you can only unlock or not unlock recipes, only **0.0 or 100.0 percent** works.
* RewardDropChancesInPercent => For the normal DropChance. But only the probability is modified, not the number. For example, if only 20.0% is set and a probability of 80% was specified, it becomes 0.2*0.8 = 0.16 aka 16% probability. Possible from **0.0 to 100.0 percent**.
* RewardSilkTouchDropChancesInPercent => For the caution DropChance. See normal drop chance.
* RewardEnchantmentOffersInPercent => For the enchantment offers. Since only integers are allowed, only **0.0 or 100.0 percent** is possible.
* RewardEnchantmentsInPercent => For the level of possible enchantments. Since only integers are allowed, only **0.0 or 100.0 percent** is possible.
* RewardCommandsInPercent => For all values in reward commands. Please note that these are triggered immediately upon activation. Or if players are offline, the next time they come online. (Attention! If the Global Technology is written as a Temporary Technology, the player will not receive any rewards if he only comes online after it expires!) Possible from **0.0 to 100.0 percent**.
* RewardItemsInPercent => For all values in reward items. Please note that these are triggered immediately upon activation. Or if players are offline, the next time they come online. (Attention! If the Global Technology is written as a Temporary Technology, the player will not receive any rewards if he only comes online after it expires!) Possible from **0.0 to 100.0 percent**.
* RewardModifiersInPercent => For all values of the modifiers. Please note that these are triggered immediately upon activation. Or if players are offline, the next time they come online. (Attention! If the Global Technology is written as a Temporary Technology, the player will not receive any rewards if he comes online after it expires!) Possible from **0.0 to 100.0 percent**.
* RewardValueEntryInPercent => For all values in ValueEntry. Please note that these are triggered immediately upon activation. Or if players are offline, the next time they come online. (Attention! If the Global Technology is written as a Temporary Technology, the player will not receive any rewards if he comes online after it expires!) Possible from **0.0 to 100.0 percent**.

# Evaluation cycle
The evaluation of the survey can be controlled very specifically.<br>
In the config file, the path **'Do.TechnologyPoll.DaysOfTheMonth_ToProcessThePoll'** is intended for this purpose.<br>
In the end you can specify two formats there:
1. **'Time':'Day of the week in capital letters and in English':'Week of the month'**<br>
Example: **'20-00:SUNDAY:FIRST'** describes that it should be executed at 20:00 on the first Sunday of the month. 'SUNDAY' can be replaced with any day of the week and 'FIRST' can be 'SECOND', 'THIRD', 'FOURTH' and 'FIFTH', since there are not 28 days (or 4 weeks) in the month but 30.4 days (or 4.34 weeks) on average.
2. **'Time':'Day of the month'**<br>
Ex: **'20-00:1'** describes that it should be executed at 20:00 on the first day of the month. No matter what day of the week it is.