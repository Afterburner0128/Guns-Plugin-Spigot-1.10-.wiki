#Table of Contents
*THIS PAGE IS INCOMPLETE*
# Before You Get Started
This guns plugin uses a series of customizable YAML Configuration files to change, and customize a series of weapon parameters, to create the desired weapon of choice. Operation is fairly simple, however it does require knowledge of what each configuration file, and parameter of that configuration file consists of and does.
## Commands
`/guns give <WeaponID>` Gives the player a the weapon specified by the ID.
`/guns list` Shows the player all the possible weapons they can retrieve.
## Item ID System
Item ID's are numerical values the game uses to determine which block is which. Item ID's also contain their data, or subitem value, how many items the game will give you, and if the item is breakable or not. Item ID's are set in this format: Item ID, Item Data, Item Amount, Unbreakable <true/false>. When setting the data value, if the item doesn't have a data value other than one, the data value will be ignored, and will return a value of 0. If the item has a durability bar, the item will be damaged to the extent of the data value (for example if an item has a durability of 60 hits, and the data value is equal to 1, the game will provide an item with a durability of 59). This is very useful for 3D resource packs, that have different item models for each durability value, these are called Item Predicates. When using an item with a durability bar, and setting a data value, the unbreakable setting must be set to true.
## Linking Configuration Files
This plugin uses several configuration files in order for every aspect of the weapon to function. Configuration files are linked by setting the ID of the configuration to that where it is required. This tells the plugin to search for the information in that section of the file.

Guns Configuration  
```
M1Garand:  
  Ammo Parameters:
    Projectile Set: M1GarandBullet 
```
Projectiles Database  
```
M1GarandBullet:  
   Projectile Set Name: M1GarandBullet 
``` 

As you can tell the "Projectile Set Name" is equal to the configuration section name "M1GarandBullet", and that name is used to identify the "Projectile Set" in the guns configuration. 

# Configuration Files
To be able to use this plugin, you need to understand how to use the configuration files. The basis of this idea is very simple, the plugin sets a bunch of parameters, and values that need to be filled with either a discrete(one or the other value), or a continuous(a range of values) variable. However the problem arises, as config files don't contain descriptions of what each value does. Here I will explain what each value does.
## Guns Configuration
This configuration is where you store all of the data for your guns. Think of it as the core component that all the other parameters connect to, sort of like a motherboard. Multiple configurations have to connect to this configuration in order for the plugin to function properly. 
```
ConfigurationSection:
  Item Parameters:
    Name: <Weapon Name>
    ID: <WeaponID>
    Weapon Item: <Item ID, Item Data, Item Amount, Unbreakable<true/false>>
    Weapon Description: §aStandard Infantry Rifle
  Ammunition Parameters:
    Ammo Item: 264, 0
    Ammo Capacity: 8
    Remove Ammo Individually: false
    Projectile Set: M1GarandBullet
  Weapon Operation:
    Attachment: true, M7GrenadeLauncher
    Shoot Delay: 3
    Reload Delay: 56
    Firearm Type: SEMI-AUTOMATIC
    Damage Set: M1GarandDamage
    Automatic Reload: false
    Right Click to Shoot: true
    Jamming: false, 1000
    Scope: false
    Zoom Level: 2
    Weight: 0
    Crafting: false, M1GarandCrafting
  Sound Parameters:
    Shoot Sound: ENTITY_BLAZE_DEATH, 1, 1
    Reload Sound: ENTITY_CAT_PURREOW, 1, 1
    Hammer Sound: BLOCK_CHORUS_FLOWER_GROW, 1, 1
```
### Item Display Name
`Name: <Weapon Name>`  
Sets the weapons display name. To add colour to the name use the standard formatting code text "§".
### ID
`ID: <WeaponID>`  
This is the string the plugin looks for whenever the guns command, and any other event requiring data from the config. This string must be the exact same as the Configuration Section the weapon data is stored. The Configuration Section, and the ID, cannot have spaces, commas, semicolons, colour codes, etc.

For example:  
```
M1Garand: <-- Must be that same as the ID.
  Item Parameters:
    Name: §eM1 Garand
    ID: M1Garand <-- Must be the same as the Configuration Section.
```
### Weapon Item:
`Weapon Item: <Item ID, Item Data, Item Amount, Unbreakable<true/false>>` Sets the item that acts as the weapon. For example if you set the Weapon Item as `Weapon Item: 292, 1, 1, true`. Whenever you right click this item (so long as the item was obtained using the `/guns give` command), the weapon will shoot. For more information on the Weapon Item value see the `Getting Started` section, under `Item ID System`.