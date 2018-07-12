## Status Effects

### Ice Elemental
* Slows down enemy by 20%
* 10% chance of activation on hit
* Cannot stack, can reset
* Depletes enemy `ElementalIceResistance` meter on hit
* Causes frostbite when `ElementalIceResistance` is completely depleted
* Frostbite weakens enemy defense and attack

### Fire Elemental
* Burns enemy
* 50% chance of activation on critical hit
* The hp lost from burning cannot be regenerated (or healed)
* The damage that enemy takes from burning is calculated based on enemy's `ElementalFireResistance` and attacker's `ElementalFireDamage`
* Can stack a maximum of 3 times