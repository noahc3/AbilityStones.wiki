The Advanced Ability Infuser is a higher level stone infuser.

## Mechanics

The Advanced Ability Infuser has many differences over its simpler counterpart:

* It creates [Adept Ability Stones](https://github.com/noahc3/AbilityStones/wiki/Adept-Ability-Stones).

* It has more abilities available for infusion.

* It allows for abilities with multiple ingredients.

* It can infuse multiple abilities onto one stone.

* It can increase the time the stone can be used.

* The amount of dust consumed is dynamic and curved.

To infuse multiple abilities, just combine multiple infusions' ingredients across the four available slots.

| One Ability | Two Abilities |
|:-----------:|:-------------:|
|<img src="https://puu.sh/xlT9q/bf88b370b8.png" width="300">|<img src="https://puu.sh/xlTdJ/a019bcce9a.png" width="300">|

### Dust Cosumption Curve

The amount of [magical dust](https://github.com/noahc3/AbilityStones/wiki/Magical-Dust) consumed when infusing is curved based on the number of real abilities (ie. non-upgrades) applied to the stone. When only one ability is present, the dust consumption will match the cost of the ability applied. A second ability would have it's dust cost added to the current dust cost, and then dust cost is reduced by 2. A third ability would have its dust cost added to the previous total, and then the dust cost is once again reduced, this time by 4. The same goes for the fourth ability, except the dust cost is reduced by another 6.

Here's a table to help explain:

| **# Of Abilities** | **Total of Ability Dust Costs** | **Dust Cost Subtracted**       | **Final Dust Consumed** |
|:------------------:|:-------------------------------:|--------------------------------|:-----------------------:|
|          1         |                7                | 0 [(1 * 2 - 2)]                  |            7            |
|          2         |                14               | 2 [(2 * 2 - 2) - (0)]          |            12           |
|          3         |                21               | 6 [( 3 * 2 - 2) - (0 + 2)]     |            15           |
|          4         |                28               | 12 [(4 * 2 - 2) - (0 + 2 + 4)] |            16           |

If you still don't understand, just try it out. The Advanced Ability Infuser reports how much dust will be consumed in the interface.

<img src="https://puu.sh/xlUqF/a28b11f7db.png" width="300">

## Crafting Recipe

<img src="https://puu.sh/xlR5N/e47fd83517.png" width="300">

## Available Abilities & Upgrades

For more information on how each ability works, see [Adept Ability Stones](https://github.com/noahc3/AbilityStones/wiki/Adept-Ability-Stones).

### Abilities

|        **Ability**        | **Dust Cost** |                          **Ingredients**                         |
|:-------------------------:|:---------:|:----------------------------------------------------------------:|
|      Fire Resistance      |     7     |                • Potion of Fire Resistance (8:00)                |
|        Invisibility       |     7     |                  • Potion of Invisibility (8:00)                 |
|          Leaping          |     7     |                   • 1 x Potion of Leaping (II)                   |
|        Night Vision       |     7     |                • 1 x Potion of Night Vision (8:00)               |
|        Regeneration       |     7     |                 • 1 x Potion of Regeneration (II)                |
|          Strength         |     7     |                   • 1 x Potion of Strength (II)                  |
|         Swiftness         |     7     |                  • 1 x Potion of Swiftness (II)                  |
|      Water Breathing      |     7     |              • 1 x Potion of Water Breathing (8:00)              |
|         Saturation        |     7     |                    • 1 x Regular Golden Apple                    |
|         Resistance        |     7     |                         • 1 x Iron Block                         |
|           Flight          |     20    |         • 8 x Feather<br>• 1 x Diamond Block<br>• 2 x Gold Block         |
|        Item Repair        |     20    |             • 1 x Diamond<br>• 1 x Gold Ingot<br>• 1 x Anvil             |
| Weapon Cooldown Reduction |     20    | • 1 x Potion of Swiftness (3:00)<br>• 1 x Armor Stand<br>• 3 x Gunpowder |

### Upgrades

|     **Upgrade**    | **Dust Cost** | **Ingredients** |
|:------------------:|:-------------:|:---------------:|
| Time Amplification |       2       |   • 1 x Clock   |