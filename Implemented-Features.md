# Implemented Features of Odd Power

### Dummy Generator
* Generates power[1] when dummy above it dies
* Spawns new dummy from inventory

### Explosion Generator
* Generates power[1] when an explosion occurs where the generator is within the radius
* Absorbs the explosion and nullifies all damage that would be done
* The generator can only absorb an explosion when it is off cooldown[1]

### Upgrades
* Each generator can hold three upgrades at a time
* Each upgrade is additive. Three 2x capacity upgrades only has a total effect of 4x capacity rather than 8x
* Production upgrade increases FE generated per generation event
* Capacity upgrade increases FE that can be stored. Useful for explosion generator as some explosions may generate over the base capacity

---
[1] Configurable value