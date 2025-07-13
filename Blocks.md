Womp's Shellfish Mod adds several different blocks to the Minecraft, of which span a whole variety.


## **Plants**

There are a total of 10 plants added in this mod, 6 of which are sea plants and 4 of which are land plants. They all generate naturally, are compostable in the composter, and are as follows:

### **Sea Plants**

The sea plants of this mod are aquatic-related plants and can be consumed by all shellfish that breed in this mod. They all as well generate in aquatic biomes to ensure that nearly every aquatic biome has some new plant worldgen. They are as follows:

* ![Rockweed](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/rockweed.png) **Rockweed:**
    * Generates in: Oceans, Cold Oceans, and Frozen Oceans, both deep and not deep
    * Is fertilizable with bonemeal to make Tall Rockweed
    * Can be placed on almost any block underwater

* ![Water Lettuce](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/water_lettuce.png) **Water Lettuce:**
    * Generates on the surface of water in: Swamps, Marshes, and the ponds of Plains, Forests, Birch Forests, Savanas, Jungles, and Dark Forests
    * Has an option for a 3D texture (enabled by default -> Shellfish Graphics Mode default or fancy)
    * Destroyed by boats
    * Able to be stepped on by entities

* ![Paddleweed](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/paddleweed.png) **Paddleweed:**
    * Generates in: Oceans, Warm Oceans, and Lukewarm Oceans
    * Can only be placed on mud or sand

* ![Eelgrass](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/eelgrass.png) **Eelgrass:**
    * Generates in: Oceans, Cold Oceans, Warm Oceans, Lukewarm Oceans, and Marshes
    * Can only be placed on mud or sand
    * Is not fertilizable but has natural large and small variants

* ![Sea Lettuce](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/sea_lettuce.png) **Sea Lettuce:**
    * Generates in: All Oceans that are not deep
    * Has an option for a 3D texture (not enabled by default -> Shellfish Graphics Mod fancy only)
    * 3D model also has a subtle animation in addition to 2D model
    * Is fertilizable with bonemeal into a larger variant
    * Can be placed on almost any block underwater

* ![Moss Balls](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.21.5/src/main/resources/assets/shellfish/textures/item/moss_ball_spawn_egg.png) **Moss Balls:**
    * Added as entities rather than blocks to allow more mobility
    * Generate in: Rivers and Frozen Rivers
    * Can be picked up in buckets
    * Have no drops -> use buckets for transportation
    * Have large and small variants that are naturally and randomly assigned
    * Can survive underwater indefinitely and on land only for extended periods of time

### **Land Plants**

The land plants of this mod are all plants designed for the Marsh where they generate, and they are **not** for nor bait for the shellfish as they are more land based. They all can only be placed on dirt blocks, sand blocks, clay, and mud. As well, they all are able to grow with bonemeal and have tall and short variants. They are as follows:

* **Water Grass:**
    * Has the same texture and basic properties as regular grass
    * Can be placed **only** in one block deep water, no deeper and not on land
    * Essentially just grass that can be placed in water

* ![Wheatgrass](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/wheatgrass.png) **Wheatgrass:**
    * A new variant of grass that is more yellow on top and green on bottom
    * Drops wheat seeds occasionally, and rarely, the tall variant can drop wheat
    * Can be placed both on land and up to 1 block deep in water

* ![Cattail](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/cattail1.png) **Cattail:**
    * One of the two Marsh flower-type plants
    * The plant starts un-bloomed when placed, and with bonemeal a bloomed short version will be achieved
        * With another bonemeal to the bloomed short version, the tall version will be achieved
    * Can be placed both on land and in 1 block deep water
    * Generates near water in the Marsh
    * Can be crafted into brown dye
    * Drop without shears, but to get the tall block shears must be used or else two short versions will drop

* ![Pickerelweed](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/pickerelweed.png) **Pickerelweed:**
    * The other of the two Marsh flower-type plants
    * Just as with cattails, the plant starts un-bloomed when placed, and with bonemeal a bloomed short version will be achieved
        * With another bonemeal to the bloomed short version, the tall version will be achieved
    * Can be placed both on land and in 1 block deep water
    * Generates near water in the Marsh
    * Can be crafted into purple dye
    * Drop without shears, but to get the tall block shears must be used or else two short versions will drop


## **Shellfish Traps**

This mod introduces a brand new fishing mechanic in order to fish for shellfish: trapping. The traps work as follows:
* Each trap has a select durability and repair items, indicated by the bar in the GUI
    * Per each output, the durability drops by 1
    * When the trap durability reaches 0, the trap breaks and is not usable until repaired
    * Each trap has dedicated repair items; right click on a trap with a repair item to repair it
* Each trap is able to trap in select biomes for different shellfish
    * For Vanilla Minecraft biomes and what this mod adds, all shellfish traps can trap in: both rivers, all oceans, both swamps, and the marsh
    * Each trap produces different treasures depending on its current biome
    * All traps produce the same shellfish at different frequencies, but these shellfish vary per biome
* Inside of the trap:
    * There are two halves to the trap: bait slot on the left, small inventory of 18 slots on the right
    * To trap, a bait can be placed in the bait slot and the arrow on the GUI will indicate trapping progress
        * These baits include: raw crayfish, raw lobster, raw crab, raw shrimp, raw sea snail, sea urchin, raw uni, raw clam, raw oyster, raw mussel, cod, salmon, pufferfish, tropical fish, rockweed, water lettuce, paddleweed, eelgrass, sea lettuce, kelp, seagrass, shellfish bait, dried shellfish bait
    * The duration of trapping varies per trap
    * Upon completion, one bait will be removed and trapping results will be added to the trap inventory
    * The traps can output the following: raw crayfish, raw lobster, raw crab, raw shrimp, raw sea snail, treasure items, and junk items
    * With regular shellfish bait in use: chances of trapping vegetarian shellfish (shrimp and sea snails) are raised
    * With dried shellfish bait in use: chances of trapping carnivorous shellfish (crayfish, lobsters, and crabs) are raised
* Outside of the trap:
    * With a shellfish graphics mode option of default or fancy, the current bait slot item is displayed in the trap
    * Traps can only trap if they are: on top of a solid non-hopper block, touching water sources on ≥3 sides, and have one trap opening accessible
    * After all slots of a trap inventory are filled, the trap will stop trapping until emptied

The types of traps include the following (Note: all junk and treasure chances are for without the specific shellfish bait items that this mod adds):
* ![Shellfish Trap](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/shellfish_trap_front.png) **Shellfish Trap:**
    * Crafted from 8 chains in an O pattern
    * Max durability: 150
    * Trap time: 45 seconds
    * Chance of treasure: 5%
    * Chance of junk: 30%
    * Repair item: iron --> repairs 50 durability

* ![Reinforced Shellfish Trap](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/reinforced_trap_front.png) **Reinforced Shellfish Trap:**
    * Crafted from a Shellfish Trap surrounded by 4 pearls
    * Max durability: 300
    * Trap time: 35 seconds
    * Chance of treasure: 15%
    * Chance of junk: 15%
    * Repair item: iron --> repairs 50 durability, pearl --> repairs 100 durability
    * 50% chance of trapping 2 shellfish rather than 1


## **Miscellaneous Blocks**

* ![Sea Snail Eggs](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/sea_snail_eggs_block.png) **Eggs:**
    * Laid by shellfish after breeding (see the [entities](https://github.com/Womp6/womps-shellfish-mod/wiki/Entities) page for which)
    * They can only be placed on the ground underwater
    * Unless if they are a result of a player placing them, they carry over the parents' variants
    * When placed, the eggs will begin hatching
    * After a random time between 3 and 10 minutes, the eggs will automatically hatch into baby shellfish
    * If a player right clicks on an egg with an empty bucket, they can pick up the eggs as caviar

* ![Sea Snail Shell](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/sea_snail_shell.png) **Shells:**
    * Generate naturally on beaches
    * Are blocks representing the shells of sea snails, clams, oysters, and mussels

* **Driftwood:**
    * Generates in the water in marshes or on beaches as "beached driftwood"
    * Can be crafted into 2 sticks
    * Can be used as furnace fuel, but only last for 1 item (200 ticks)
    * Can be burned

* ![Clam Sand](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/clam_sand1.png) ![Oyster Clay](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/oyster_clay1.png) ![Mussel Mud](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/mussel_mud1.png) **Sand / Clay / Mud Blocks:**
    * These are sand, clay, and mud blocks that contain clams, oysters, or mussels
    * When broken, these blocks will produce regular drops, along with their inhabitant as an item
    * These blocks generate naturally in the biomes that their corresponding inhabitants can spawn in

* ![Dead Oyster Block](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/dead_oyster_block.png) **Dead Blocks:**
    * Are blocks representing a buildup of dead clams, oysters, and mussels in the ocean
    * Generate where their corresponding shellfish spawn naturally
    * Drop the shells of their corresponding shellfish