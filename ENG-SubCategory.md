SubCategory, SCat for short, is the second level of the technology tree.<br>
SCat are created by Yaml files. The file name is to be understood as an internal name. It is essentially a cross-reference for the plugin in internal processes.
The following values ​​can be defined:
* Display name: Is the name that is displayed in Guis etc. (But not as the display name of items). It can be written with color.
* [[PlayerAssociatedType|ENG-How-to-PlayerAssociatedType]]: Defines which technology tree this scat is for.
* GuiSlot: Defines where the item representing the scat is displayed in the Gui. Where 0 is the first place.
* IfSubCategory:
* * OverlyingMainCategory: The internal name of the MCat to which the Scat belongs.
* RequirementToSee:
* * [[ConditionQuery|ENG-How-to-ConditionQuery]]: A list of instructions that define what requirements players need to be able to see the scat and thus also access its technologies. It is possible to remove these instructions, making them always visible to players.
* * ShowDiffrentItemIfYouNormallyDontSeeIt: A Boolean value which, when set to 'True', will show the player the item at 'ItemIfYouCannotSee' even though they do not have the requirements.
* * ItemIfYouCannotSee: The [[Item definition|ENG-How-to-Items]] for the Gui if the player cannot see the scat and 'ShowDiffrentItemIfYouNormallyDontSeeIt' is set to 'True'.
* * ItemIfYouCanSee: The [[Item definition|ENG-How-to-Items]] for the Gui if the player has fulfilled the requirements of the Scat.