#Table of Contents

# Before You Get Started
This guns plugin uses a series of customizable YAML Configuration files to change, and customize a series of weapon parameters, to create the desired weapon of choice. Operation is fairly simple, however it does require knowledge of what each configuration file, and parameter of that configuration file consists of and does.
### Item ID System
Item ID's are numerical values the game uses to determine which block is which. Item ID's also contain their data, or subitem value, how many items the game will give you, and if the item is breakable or not. Item ID's are set in this format: Item ID, Item Data, Item Amount, Unbreakable <true/false>. When setting the data value, if the item doesn't have a data value other than one, the data value will be ignored, and will return a value of 0. If the item has a durability bar, the item will be damaged to the extent of the data value (for example if an item has a durability of 60 hits, and the data value is equal to 1, the game will provide an item with a durability of 59). This is very useful for 3D resource packs, that have different item models for each durability value, these are called Item Predicates. When using an item with a durability bar, and setting a data value, the unbreakable setting must be set to true.
### Linking Configuration Files
This plugin uses several configuration files in order for every aspect of the weapon to function. Configuration files are linked by setting the ID of the configuration to that where it is required. This tells the plugin to search for the information in that section of the file.

Guns Configuration  
`M1Garand:`  
`  Ammo Parameters:`  
`    Projectile Set: M1GarandBullet`  
Projectiles Database  
`M1GarandBullet:`  
`  Projectile Set Name: M1GarandBullet`  

As you can tell the "Projectile Set Name" is equal to the configuration section name "M1GarandBullet", and that name is used to identify the "Projectile Set" in the guns configuration. 