# Icon
![](https://i.gyazo.com/fef617b834eba25ed4cde1e014a63d11.png)

# Description
This skill will make Crafting a new challenge, optional, at the beginning of the game. Making it more costly to craft, but with a lower crafting cost at higher levels of crafting.

# Configs
## Enablers

### Enable Crafting Mod
Enables or Disables the Crafting Skill.

## Multipliers

### Multiply the Crafting Skill Increase
When you are granted EXP for crafting this will multiply that amount.

> _**`Default is 1`**_

### Change the Starting Multiplier in Crafting Mod
The Base Required amount to craft an object at Crafting Skill level 0. This will multiply the Vanilla Base Amount by the presented number.

> Example: Club need 6 wood, with this being as default 2, it will instead require 12 wood
> 
> _**`Default is 2`**_

### Set the Middle Level of the High Levels Crafting Mod
This is where the resources will require the vanilla default amount to craft. Lower to this number it will require more, higher it will require less.          

> This number can be set to 0 so it won't multiply the required amount at level 0 and it can also be set to 100 so it won't divide the required amount at any level, making it harder.
> 
> _**`Default is level 50`**_

### Change the Ending Multiplier in the Crafting Mod
The Required amount to craft an object at Crafting Skill level 1000. This will divide the Vanilla Base Amount by the presented number.

> Example: Club need 6 wood, with this being as default 2, it will instead require 3 wood
> 
> _**`Default is 2`**_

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
> 
> 2 - ((0.02 * (1 / (50 / 100))) * (2-1))
> 
> 2 - (0.04 * 1)
> 
> 1.96
> 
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
