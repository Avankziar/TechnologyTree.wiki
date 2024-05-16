The TT plugin is able to import and convert experiences from the JobsReborn plugin into TTExp.<br>
In order for this to happen, the JobsReborn data must be on the same MySQL database as TT.<br>
Two things must also be entered in the config:
* The path **'Do.Import.JobsReborn.Active'** must be set to **'true'**. So that the import is active.
* The path **'Do.Import.JobsReborn.MaxJobsPerPlayer'** must contain the correct information about how many jobs the player was previously able to hold. This is important for the calculation of JobsReborn.

Don’t forget to back up your JobsReborn data!
If everything is set up, when the player joins, their information will now be searched for in the JobsReborn plugin. When the player is found, the experience of all jobs ever owned will be evaluated and credited to the player as TTExp. The player will then be deleted from the JobsReborn data.