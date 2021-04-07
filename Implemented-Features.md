# Implemented Features of Odd Power

### Dummy Generator
* Generates power[1] when dummy above it dies
* Spawns new dummy from inventory

### Explosion Generator
* Generates power[1] when an explosion occurs where the generator is within the radius
* Absorbs the explosion and nullifies all damage that would be done
* The generator can only absorb an explosion when it is off cooldown[1]

### Incinerator Generator
* Creates power[1] by burning items that are given to it
* Cannot burn upgrades

### Peltier Generator
* Creates power[1] from the difference between temperatures on opposite sides
* Both pairs of opposite sides will generate power
* Blue ice and packed ice will melt into water over time
* Any block can be given a temperature value[1]

### Gravity Generator
* Creates power[1] based on how far the block has fallen
* Is a falling block

### Methane Trap and Generator
* Creates power[1] based on surrounding cows
* Has a area of effect that is a 5x5x3 cube that exists below it

### Upgrades
* Each generator can hold three upgrades at a time
* Each upgrade is additive. Three 2x capacity upgrades only has a total effect of 4x capacity rather than 8x
* Production upgrade increases FE generated per generation event
* Capacity upgrade increases FE that can be stored. Useful for explosion generator as some explosions may generate over the base capacity

---
[1] Configurable value