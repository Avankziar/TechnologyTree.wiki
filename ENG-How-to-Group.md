# Introduction
In TT, groups are an association of players that is not limited in time.<br>
Groups can be founded by any player who can afford the creation permission and the necessary costs. (The costs can be changed)<br>
Once created, each group has direct access to the technology tree of the [[PlayerAssociatedType|ENG-How-to-PlayerAssociatedType]] GROUP.

# Settings
In the config file you can change some values according to your wishes.<br>
* **'Group.Creation.Cost.TTExp'** houses the formula to determine costs for creating a group.
* **'Group.Level.MaximumAchievableLevel'** which represents the maximum achievable level of a group. [[See below|ENG-How-to-Group#level]]
* **'Group.DailyUpkeep.Active'** uses a boolean value to determine whether daily knowledge maintenance is carried out for groups. Should only be done on one server. [[See below|ENG-How-to-Group#upkeep]]
* **'Group.DailyUpkeep.Time'** is a time format that determines what time the daily knowledge maintenance takes place.
* **'Group.DailyUpkeep.ActiveFromLevel'** is an indication of the level from which groups are asked to pay for daily knowledge maintenance.
* **'Group.DailyUpkeep.CounterFailedUpkeepToReduceGroupLevel'** determines how many days groups that have to pay for daily knowledge maintenance cannot pay it in full. On the specified day, as well as repeated insolvency, the group level is reduced by one and the counter is reset.
* **'Group.DailyUpkeep.Fromula'** sets the formula after which the daily knowledge maintenance is calculated for each group.
* **'Group.DailyUpkeep.Default.XXX'** determines the default TTExp submission of the player with this rank within the group. XXX symbolizes rank. Note, standard TTExp charges as well as player-specific TTExp charges can be set within the group.
* **'Group.Level.CostsForIncreasingLevel"'** sets the formula for how much it would cost to increase the group level by one.
* **'Group.Member.TotalAmountPerLevel.Player'** sets the formula for how many players can be in a group. Notes, the formula allows a dynamic change that tracks the technologies researched and the group level.
* **'Group.Member.TotalAmountPerLevel.XXX'** determines the formulas that determine the maximum number of players per rank.

#Rank
There are ranks for groups. These are as follows:<br>
* MASTER(0) => The Master, strictly speaking the second highest rank. But the highest rank to be awarded.
* VICE(1) => The deputy.
* COUNCILMEMBER(2) => The council member.
* MEMBER(3) => The normal group member.
* ADEPT(4) => The group's contender/follower. Strictly speaking, the lowest rank within a group. The number of possible adepts within a group is only limited by the maximum number of players in the group.
* INVITEE(5) => Technically a group rank. However, it is only there to determine that a certain player has been explicitly invited to the group.
* APPLICANT(6) => Technically a group rank. However, it is only there to determine that a certain player has applied to a group.

The number behind the ranks has several meanings.<br>
On the one hand, they have a causal connection with the [[group privileges|ENG-How-to-Group#privilege]], more on that below. On the other hand, it shows the direct ranking of the ranks. The smaller the number, the higher the rank.<br>
However, as already described, any player with a rank higher or equal to **INVITEE(5)** is not a member of the group. This means you don't get access to the advantages of technologies that have already been activated, but you also aren't subject to any taxes.

In addition to all of this, there is also the theoretical rank of Grandmaster. In most cases this is the founder of the group. This person has all privileges and can also grant all privileges to other group members. The Grandmaster **ALWAYS** has the rank of **MASTER** within him and cannot be demoted or, logically, promoted.

# Privilege
Privilege or a right that players within a group possess.<br>
There are following privileges (which are also causally related to the ranks):
* CAN_SETINDIVIDUAL_DAILY_UPKEEP(0) => Allows you to set player-specific TTExp knowledge upkeep/duties.
* CAN_KICK(0) => Allows players to be kicked out of the group.
* CAN_SETDEFAULT_DAILY_UPKEEP(0) => Allows you to set the default TTExp knowledge maintenance per rank.
* CAN_PROMOTE(1) => Can promote other group members. (But not yourself)
* CAN_DEMOTE(1) => Can demote other group members. (But not yourself)
* CAN_INCREASE_LEVEL(1) => Can increase the group level. The costs come from the groupaccount.
* CAN_RESEARCH(2) => Can unlock technologies in the GROUP technology tree.
* CAN_SENDINVITE(2) => Can invite players outside the group to the group.
* CAN_ACCEPT_APPLICATION(2) => Can accept applications from other players who are not in a group.

Now causal rank does not equal privilege.<br>
Because as soon as you join the group, you are an adept without rights.<br>
For an example, let's assume that Player A is promoted from Grandmaster to the rank of VICE and Player B is promoted to the rank of COUNCILMEMBER.<br>
This promotion initially has **NO** influence on the possession of privileges, because privileges have to be awarded separately!<br>
Let us further assume that ONLY the causal rights are awarded to the respective players.<br>
Case 1:<br>
Player B now tries to grant the **CAN_RESEARCH** privilege to player A. This is not permitted because although Player B has achieved the causal rank for this privilege, Player A generally has a higher rank. And modifying privileges of higher ranked group members is not allowed. At the same time, player A cannot award the right to himself, even if the causal rank is reached (or even exceeded). Because you can only deprive yourself of a privilege, but you cannot forgive it.
Case 2:<br>
Now player A tries to give the privilege **'CAN_PROMOTE'** to player B. Since player A has the privilege himself AND is higher in rank than player B, player A can grant the privilege even though player B does not have the causal rank for it.<br>
Meaning the causal rank is there so that you can also give the right to other players if you have it yourself. This allows group members of a low rank to be given a privilege, but they cannot pass it on themselves.

Short note for promoting and demoting group members.<br>
Provided you have the privilege to do so, you cannot promote or demote players who are higher in rank than you.<br>
Players who can promote/demotion can only promote other group members who are below them in rank up to their own rank.
This means that a COUNCILMEMBER can only promote an ADEPT or MEMBER to a maximum of one COUNCILMEMBER.

#Upkeep
Upkeep is divided into two things.

Member maintenance is about members of a group, the group itself, paying TTExp daily. This member maintenance can be controlled in two ways. Firstly through the rank-based member maintenance, also known as standard maintenance. This maintenance applies whenever players are promoted/demoted within the group. As well as when joining the group.<br>
The second way to control is through player-linked member maintenance. This can always be set to any player by command. But keep in mind that if this is done with too many members, you may no longer be able to maintain the group's maintenance.

Group maintenance is about the group itself making a kind of contribution to the “server”. This mechanic can be thought of as the amount of knowledge required to maintain the accumulated level of knowledge. (This means the [[GroupLevel|ENG-How-to-Group#level]]).

Another way to get TTExp into the group is to donate your TTExp to the group. Each player in each group can donate their TTExp by adding an optional group name at the end of the command. If a player is in a group and wants to donate his own group, he can leave the optional group name at the end of the command.

Now why is all this maintenance so interesting? Well, the plugin determines the group maintenance using a formula. This maintenance is now deducted every day via config. If the maintenance is not paid on the day itself with the income from the member maintenance or with the TTExp stored in the knowledge account, the group will be moved up by one on a counter.<br>
If an X number of days are reached on this counter (standard is 7 days), the group loses a group level. This means that if the group had level 5, they then only have 4. The counter is then reset to 0.<br>
If the group is able to settle everything within the time limit, the counter is reduced by one until 0 is reached again.

# Level
The level refers to the status of the group.<br>
A group's level can affect several things. The idea behind it is that this value is used as a number for formula calculation for the number of maximum players within the group, as well as the maximum number of players per rank. In addition, it can be used to calculate the costs for the next higher level, the costs for researching group technologies as well as it canbe used to determine which technologies the group could already unlock.<br>
The group level can therefore be understood as a kind of tier system for group technologies. For example, when a group has reached the next level, it can suddenly unlock new things. But also the other way around, that if you lose a level, see [[Upkeep|GER-How-to-Group#upkeep]], you will be removed from certain technologies again (Tip! If temporary technologies etc. are used in group technologies, for example . If a level is lost, these benefits may no longer expire and cannot be renewed).