# Icon

# Description

Each fish has it's own Stamina Drain, there are 3 type of fishes at vanilla, with the Variety, there are infinity of them, each of them, based on the type of fish and size will Drain more or less Stamina.

# Configs
## Enablers

### Enable Fishing Skill
Enables or Disables the Fishing Skill

`Default True`

### Enable Fish Drop Amount Mod
Enables or Disables the Fish Drops modification. Making it drop more based on your skill and the fish's size.

`Default True`

### Enable Fish Base Chance of Hook Mod
Enables or Disables the Fish base hook chance, making it hook all the time at level 100. The vanilla value is 0.1, so you have a 10% by default of the fish hooking to the Fishing Rod.

`Default True`

### Enable Stamina Drain Decrease Mod
Enables or Disables the Stamina Drain Decreases modification to the fish and fishing rods. 

`Default True`

### Enable Fishing Auto Hook
Enables or Disables the Fish to get Hooked Automatically, with a chance, once you reach X amount of Fishing Skill Level.

`Default True`

### Enable Fish Variety
Enables or Disables the Fish Variety, changing the speed, sizes and drop amounts.

`Default True`

## Multipliers

### Fish Drop Multiplier
This multiplies the amount of Raw Fish dropped by the fish, based on diferent variables.

`Default 2.5`

### Fish Stamina Usage Divider
Divides the amount of stamina usage done by _the fish_.

`Default 1.5`

### Fishing Skill Increase Multiplier
When the player is Granted EXP for fishing, this will multiply that value given.

`Default 2.5`

## Base values

### Fishing Skill Auto Hook Level
At this level you reach the max chance set in `Auto Hook Max Percentage` at fish will get autohooked.

`Default Fishing Skill Level 75`

### Auto Hook Max Percentage
This is the max percentage chance of the fish getting autohooked, you reach this number when you reach the Fishing Skill level set at `Fishing Skill Auto Hook Level`

`Default 50%`

### Standby Hooked Stamina Decrease
The Max amount of Stamina Decrease when you are not pulling the Fishing Rod, when you have a fish hooked, at Fishing Skill Level 0

`Default 1`

### Standby Hooked Stamina Increase
The Max Amount of Stamina Increase when you are not pulling the Fishing Rod, when you have a fish hooked, at Fishing Skill Level 100

`Default 2`

### Base Stamina Use From Pulling The Line
The Base Amount of Stamina Usage when you are Pulling the Fishing Rod, when a fish is hooked.

`Default 10`

### Base Stamina Use From Pulling The Line Rester
This will rest the Value from `Base Stamina Use From Pulling The Line`, this number is reached at Fishing Skill Level 100

> Example: So if you have `Base Stamina Use From Pulling The Line` and this number as Default, when you reach Fishing Skill Level 100 you will only use 2 Stamina. Meaning that this Number is rest by the `Base Stamina Use From Pulling The Line` (10 - 8)

`Default 8`

### Base Pull Force
This is the Base Force at you will pull the Fishing Rod, when a fish is hooked.

`Default 5`

### Base Max Pull Force
This is the Max Force at you will pull the Fishing Rod, when a fish is hooked, when you reach the Fishing Skill Level 100.

> Example: If you reach certain level, you will be granted, as default, with a total of 20 Pull Force (Base Amount 5 + Max Amount 15) = 20

`Default 15`

# Maths done in the Script

### Names
Middle
> Set the Middle Level of the High Levels Crafting Mod `Default 50`

Level
> The crafter's Crafting Skill Level, values from 0 to 1 (Level 50 would be 0.5)

Divider
> Equals the number set in: `Change the Ending Multiplier in the Crafting Mod`

Multiplier
> Equals the number set in: `Change the Starting Multiplier in Crafting Mod`

req.m_amount
> Equals the required resource amount.

getcSaves.ItemCNum
> Equals the req.m_amount in Crafting, saved in a list

req.m_amountPerLevel
> Equals the amount of resources required to Upgrade an Item.

getcSaves.ItemUNum
> Equals the req.m_amountPerLevel in Upgrading, saved in a list

### When you are Lower than the level Set in `Set the Middle Level of the High Levels Crafting Mod`
                                        
                                        if (middle == 0f)
                                        {
                                            MathsOpen = 1f;
                                        }
                                        else
                                        {
                                            MathsOpen = multiplier - ((level * (1 / (middle / 100))) * (multiplier - 1));
                                        }

                                        if (req.m_amount >= 1)
                                        {
                                            if ((getcSaves.ItemCNum * MathsOpen) < 1)
                                                req.m_amount = 1;
                                            else
                                                req.m_amount = Mathf.RoundToInt(getcSaves.ItemCNum * MathsOpen);
                                        }
                                        if (req.m_amountPerLevel >= 1)
                                        {
                                            if ((getcSaves.ItemUNum * MathsOpen) < 1)
                                                req.m_amountPerLevel = 1;
                                            else
                                                req.m_amountPerLevel = Mathf.RoundToInt(getcSaves.ItemUNum * MathsOpen);
                                        }

> Example: Lets say you are crafting a Club (6 Wood) at level 2, with middle being 50. Maths would be:
> 2 - ((0.02 * (1 / (50 / 100))) * (2-1))
> 2 - (0.04 * 1)
> 1.96
> Club: 6 * 1.96 = New Value: 11.76 -> 12

### When you are equal to the level Set in `Set the Middle Level of the High Levels Crafting Mod`
                                        
                                        if (req.m_amount >= 1)
                                        {
                                            req.m_amount = (int)(getcSaves.ItemCNum);
                                        }
                                        if (req.m_amountPerLevel >= 1)
                                        {
                                            req.m_amountPerLevel = (int)(getcSaves.ItemUNum);
                                        }

### When you are higher to the level Set in `Set the Middle Level of the High Levels Crafting Mod`                                        
                                        
                                        if (middle == 100f)
                                        {
                                            MathsOpen = 1f;
                                        }
                                        else
                                        {
                                            MathsOpen = 1 + ((level - (middle / 100)) * (1 / (1 - (middle / 100))) * (divider - 1));
                                        }

                                        if (req.m_amount >= 1)
                                        {
                                            if ((getcSaves.ItemCNum / MathsOpen) < 1)
                                                req.m_amount = 1;
                                            else
                                                req.m_amount = Mathf.RoundToInt(getcSaves.ItemCNum / MathsOpen);
                                        }
                                        if (req.m_amountPerLevel >= 1)
                                        {
                                            if ((getcSaves.ItemUNum / MathsOpen) < 1)
                                                req.m_amountPerLevel = 1;
                                            else
                                                req.m_amountPerLevel = Mathf.RoundToInt(getcSaves.ItemUNum / MathsOpen);
                                        }

> Example: Lets say you are crafting a Club (6 Wood) at level 56, with middle being 50. Maths would be:
> 
> 1 + ((0.56 - (50 / 100)) * (1 / (50 / 100))) * (2 - 1)
> 
> 1 + (0.06 * 2) * 1
> 
> 1.12
>  
> Club: 6 / 1.12 = New Value: 5.36 -> 5

SS