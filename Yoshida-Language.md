The Yoshida Language is an self developed logic language to help design dynamic and complex card designs.

## Format values

### Variables

To use define any variable just create a new value in your card design. Not in the body but in design json itself. If you create the variable with the name "var_test" then you can use the value with the syntax "$var_test".

### String Builders

### Math Builders

## Logic Parameter for automation

Every object can have an logic parameter to define some automations. Here is a list and explanation of all currently available functions.

### FOR

**Repeat the generation of an image with different values**

:small_blue_diamond:FOR#$var_name#int_from#int_to[#int_steps]:small_blue_diamond:

The '#' is to seperate the different attributes and needs to be placed! Only int_steps is optional and if not set manually is automatically equals to 1.

The $var_name can be anything like $cache_var even if the variable does not yet exist. This variable can then be used to format values based on the iteration of the loop. In the yu-gi-oh_tcg.json file this feature is used for the star levels. Here is a simplified cut from this usecase:
```json
{
    "type":         "image",
    "desc":         "Level Stars",
    "x":            ">>380 - ( $var_star_index + 1 ) * 27",
    "logic":        "FOR#$var_star_index#0#$var_monster_lvl"
}
```
This for-loop in the logic parameter will go from 0 to the value of $var_monster_lvl and write the current value to $var_star_index. In the x parameter this variable is used to generate the set off.

- $var_star_index = 4 | 380 - ( 4 + 1 ) * 27 = 245
- $var_star_index = 5 | 380 - ( 5 + 1 ) * 27 = 218

### VISIBILITY

**Set the **

### COPY
