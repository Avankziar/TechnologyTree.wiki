In TT, ConditionQuery are a series of statements as text that define requirements.<br>
The function goes back to the plugin [ModifierAndValueEntyController (Mavec)](https://github.com/Avankziar/ModifierAndValueEntryController/wiki/GER-ConditionQueryParser), which is provided through the interface with [InterfaceHub](https://github.com/ Avankziar/InterfaceHub/wiki) communicates. Both can therefore absolutely be used, or if available, an alternative to Mavec can be found.

# Comparison operators
The normal operators, in other words, the (simple) comparison options, are written as text like this:
```
"Value1:Comparison operation:Value2"
```
For explanations of Value1 or Value2 see further [[below|ENG-How-to-ConditionQuery#variable-declaration]].
Possible comparison operators are:
```
For Boolean(true/false) apply:
"==" for "equal"
"!=" for "unequal"
Example: "true:==:false" returns false(false).

For numeric values ​​(10 or 10.1)(integer, long, float and double) apply:
"==" for equal
"!=" for unequal
">" for Value1 is greater than Value2
"<" for value1 is less than value2
">=" for Value1 is greater than or equal to Value2
"<=" for Value1 is less than or equal to Value2

The following applies to text values ​​(individual characters, words or entire sentences):
"eq" (equals) for equal
"neq"(not equals) for not equal
"eqic"(equalsIgnoreCase) for equal regardless of case
"neqic"(not equalsIgnoreCase) for not equal regardless of case
"cont"(contains) for contains
"ncont"(not contains) for does not contain
"contic"(containsIgnoreCase) for contains case-insensitively
"ncontic"(not containsIgnoreCase) for case-insensitive
```

# ConditionQuery
A normal ConditionQuery is as follows:
```
a:true
b:true
if:(a):o_1
elseif:(!b):o_2
else:o_3
output:o_1:true
output:o_2:true
output:o_3:false
```
* Line 1: It's about a variable declaration. One states that **'a equals true'**. Where **'true'** is the Boolean expression for **'True'**. Or in binary the 1.
* Line 2: Also a variable declaration. Other than line 1, **'b is true'** here too.
* Line 3: This is about a query declaration. One states that **'If(if) a equals true, then go to o_1'**.
* Line 4: Query declaration. You state that **'Or if(elseif) b is not true, then go to 0_2'**. The ! before the b there is always a negation of the value itself.
* Line 5: Query declaration completion. You specify **'Or if nothing else applies (else), then continue to o_3'**. Annotation! You can give as many **if(If)** or **elseif(Or if)** statements as you want, but only one **else(Or else)**!
* Lines 6 to 8: Output. Here you can now specify what output is returned to the program. Only Boolean values ​​are output here. This is the normal case for the Technologies, Main and SubCategories, because a **True** or **False** is always expected for them.

# Variable declaration
The following is possible for a variable declaration:
```a:true => A boolean value
b:10:>:5 => A numerical comparison
c:Evan:eq:Todd => A text comparison
d:var1=sale-shop_creation_amount_:>:5 => A numerical comparison between a user-defined external variable and a number
e:var1=sale-shop_creation:==:true => A boolean comparison between a user-defined external variable and a boolean value
f:hasresearchedtech,stone_I,1:==:true => A boolean comparison between a user-defined internal variable and a boolean value.
```

The **'var1'** stands for the user with UUID 1. Or in other words, the first specified player. Mostly always the user himself.<br>
Everything that comes after the = is a unique assigned variable, here from the Sale Plugin. This variable is registered and applied by the external plugins via Mavec so that TT can also access it.

In addition to the external user-defined variables, TT also has internal user-defined variables. No reference to the user is needed here because this is assumed directly. In this case, TT asks internally whether the player has researched the technology **'stone_I' Level 1**. If he has this, TT converts this into a **'true'**, so that the following would appear afterwards:<br>
`f:true:==:true`<br>
Which would simply be **'f equals => true equals true'**. And since true equals true also means true, you could imagine that at the end there is actually the following: <br>
`f:true`

For more [[TT internal ConditionQuery Replacer|ENG-How-to-ConditionQuery-Replacer]] (custom variable) see here.

Replacers can also be taken from the [PlaceHolderAPI](https://github.com/PlaceholderAPI/PlaceholderAPI). Example:<br>
```
g:var1=%btm_home_amount%:>:5
```
Of course, you must **always** know which value (Boolean true/false, number or text) comes out. If not, there is an error.

It is also possible to switch a 'var1' plus replacer not just for the first value. You can specify a replacer on both sides:
```
h:var1=%btm_home_amount%:>:var1=%btm_warp_amount%
```
Here you compare the number of homes the player owns with the number of warps the player owns. [BungeeTeleportManager Plugin](https://github.com/Avankziar/BungeeTeleportManager/wiki)

If you need a simple mathematical formula to make a comparison, you can do this too:
```
i:var1=%raw_user_total_alltime%:>:var1=math=1000*60*60*24*5
```
Here it refers to the entire playing time of the plugin [AfkRecord](https://github.com/Avankziar/AfkRecord/wiki). This number is given in milliseconds as a "rough" number without any formatting. Now you can use the mathematical formula calculation to make it simple for the adjuster. Here you compare with 5 days.

What is also possible are so-called vanilla values ​​of the player.<br>
These are states or values ​​that players come with in Minecraft. These can be found in the [table](https://github.com/Avankziar/ModifierAndValueEntryController/wiki/GER-ConditionQueryParser#conditionvariable). These terms are also reserved, meaning they cannot be overwritten by any plugin. E.g.:
```
j:var1=PlayerName:eq:Avankziar
```
Here is a text comparison to see whether the player name is the same as 'Avankziar'.