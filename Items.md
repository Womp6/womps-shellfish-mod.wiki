This mod adds a large variety of new items to Minecraft, along with a new item group to store all of these items. These items vary; some are food items, others are mere decorative ones. Below is a full description of these items.


## **Food Items**

This mod adds a gigantic variety of food items. In fact, there are at least 5 distinct ones for every single shellfish! They are all described below.

Notes:
* Hunger is a value between 1 and 20 that represents how many hunger points are filled by eating
* Saturation is a value between 0 and 1 that modifies how long it takes to get hungry after eating
* Consumption results are items left in your inventory after eating a food)
<br>

* **Raw Shellfish:**
    * Obtained by killing a shellfish and / or trapping one (see [Shellfish Traps](https://github.com/Womp6/womps-shellfish-mod/wiki/Blocks#shellfish-traps))
        * For clams, oysters, and mussels, crafting their decorative items (see [Decorative Shellfish](https://github.com/Womp6/womps-shellfish-mod/wiki/Items#decorative-shellfish)) into raw items is also an option
    * Each provides a different level of hunger, saturation, and **unless otherwise specified,** a 50% chance of hunger 1 for 20 seconds effects (note: values follow that order as modeled by Raw Crayfish):
        * ![Raw Crayfish](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/crayfish.png) Raw Crayfish: hunger: 1, saturation: 0.2
        * ![Raw Lobster](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/lobster.png) Raw Lobster: 2, 0.3
        * ![Raw Crab](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/crab.png) Raw Crab: 1, 0.1
        * ![Raw Shrimp](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/shrimp.png) Raw Shrimp: 1, 0.2
        * ![Raw Sea Snail](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/sea_snail.png) Raw Sea Snail: 1, 0.2, consumption result: Sea Snail Shell
        * ![Sea Urchin](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/sea_urchin.png) Sea Urchin: 1, 0.1, effects: 100% chance of hunger 1 for 20 seconds, 100% chance of poison 2 for 5 seconds
            * ![Raw Uni](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/raw_uni.png) Can also be crafted into 5 Raw Uni: 2, 0.3, no consumption effects
        * ![Raw Clam](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/raw_clam.png) Raw Clam: 1, 0.2, consumption result: Clam Shell
        * ![Raw Oyster](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/raw_oyster.png) Raw Oyster: 1, 0.2, no consumption effects, consumption result: Oyster Shell
        * ![Raw Mussel](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/raw_mussel.png) Raw Mussel: 1, 0.1, consumption result: Mussel Shell

* **Cooked Shellfish:**
    * Obtained by smelting, smoking, or campfire cooking a raw shellfish item (except the specific Sea Urchin item)
    * Each provides a different hunger and saturation (note: values follow that order as modeled by Cooked Crayfish):
        * ![Cooked Crayfish](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/cooked_crayfish.png) Cooked Crayfish: hunger: 4, saturation: 0.7
        * ![Cooked Lobster](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/cooked_lobster.png) Cooked Lobster: 6, 0.8
        * ![Cooked Crab](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/cooked_crab.png) Cooked Crab: 3, 0.6
        * ![Cooked Shrimp](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/cooked_shrimp.png) Cooked Shrimp: 3, 0.7
        * ![Cooked Sea Snail](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/cooked_sea_snail.png) Cooked Sea Snail: 3, 0.6, consumption result: Sea Snail Shell
        * ![Cooked Uni](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/cooked_uni.png) Cooked Uni: 3, 0.5
        * ![Cooked Clam](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/cooked_clam.png) Cooked Clam: 3, 0.5, consumption result: Clam Shell
        * ![Cooked Oyster](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/cooked_oyster.png) Cooked Oyster: 3, 0.5, consumption result: Oyster Shell
        * ![Cooked Mussel](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/cooked_mussel.png) Cooked Mussel: 2, 0.4, consumption result: Mussel Shell

* **Burnt Shellfish:**
    * Obtained by smelting, smoking, or campfire cooking already cooked shellfish items
    * Consuming each provides a hunger of 1, a saturation of 0.1, along with poison 2 for 20 seconds, nausea 1 for 20 seconds, and hunger 2 for 20 seconds
    * The following exist: Burnt Crayfish, Burnt Lobster, Burnt Crab, Burnt Shrimp, Burnt Sea Snail (consumption result: Sea Snail Shell), Burnt Uni, Burnt Clam (consumption result: Clam Shell), Burnt Oyster (consumption result: Oyster Shell), and Burnt Mussel (consumption result: Mussel Shell)

* **Fancy Food Items:**
    * These are the food items that can be crafted using cooked shellfish items and default Minecraft items
    * There are 3 per shellfish, along with 3 extras
    * They include the following (as modeled by Shellfish Stew, the first value is hunger and the second is saturation):
        * ![Shellfish Stew](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/shellfish_stew.png) Shellfish Stew: hunger: 10, saturation: 0.9, consumption result: bowl, recipe: 1 bowl, 1 cooked shellfish, 1 carrot, 1 baked potato, 1 mushroom (red or brown)
        * ![Light Shellfish Stew](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/light_shellfish_stew.png) Light Shellfish Stew: 8, 0.9, consumption result: bowl, recipe: 1 bowl, 1 red mushroom, 1 brown mushroom, 1 cooked shellfish
        * ![Caviar Bucket](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/caviar_bucket.png) Caviar Bucket: 6, 0.9, consumption result: bucket, recipe: right click on shellfish eggs with an empty bucket
        * ![Crayfish Boil](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/crayfish_boil.png) Crayfish Boil: 20, 1.0, consumption result: bowl, recipe: 3 cooked crayfish, 1 bowl, 1 carrot, 1 beetroot, 1 baked potato
        * ![Gumbo](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/gumbo.png) Gumbo: 10, 0.9, consumption result: bowl, recipe: 2 cooked crayfish, 1 bowl, 1 cooked chicken, 1 carrot, 1 mushroom (either red or brown)
        * ![Crayfish Bisque](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/crayfish_bisque.png) Crayfish Bisque: 11, 0.9, consumption result: bowl, recipe: 1 bowl, 1 cooked crayfish, 1 milk bucket, 1 carrot, 1 beetroot, 1 baked potato
        * ![Boiled Lobster](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/boiled_lobster.png) Boiled Lobster: 7, 0.8, consumption result: bucket, recipe: smelt a bucket of lobster
        * ![Lobster Roll](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/lobster_roll.png) Lobster Roll: 13, 0.9, recipe: 1 cooked lobster, 1 bread
        * ![Lobster Salad](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/lobster_salad.png) Lobster Salad: 9, 0.8, consumption result: bowl, recipe: 1 bowl, 1 cooked lobster, 1 beetroot, 1 carrot
        * ![Crab Cake](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/crab_cake.png) Crab Cake: 8, 0.7, recipe: 1 cooked crab, 1 bread, 1 egg
        * ![Crab Dip](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/crab_dip.png) Crab Dip: 6, 0.6, consumption result: bowl, recipe: 1 bowl, 1 cooked crab, 1 milk bucket
        * ![Crab Louie](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/crab_louie.png) Crab Louie: 9, 0.8, consumption result: bowl, recipe: 1 bowl, 1 cooked crab, 1 beetroot, 1 egg, 1 milk bucket
        * ![Raw Shrimp Skewer](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/raw_shrimp_skewer.png) Raw Shrimp Skewer: 3, 0.3, effect: 50% chance of hunger 1 for 20 seconds, consumption result: stick, recipe: 3 raw shrimp and 1 stick
        * ![Cooked Shrimp Skewer](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/cooked_shrimp_skewer.png) Cooked Shrimp Skewer: 11, 0.8, consumption result: stick, recipe: smelt, smoke, or campfire cook a raw shrimp skewer
        * ![Shrimp Scampi](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/shrimp_scampi.png) Shrimp Scampi: 16, 0.9, consumption result: bowl, recipe: 1 bowl, 3 cooked shrimp, 1 bread
        * ![Shrimp Taco](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/shrimp_taco.png) Shrimp Taco: 10, 0.8, recipe: 1 cooked shrimp, 1 bread, 1 sea lettuce, 1 beetroot
        * ![Escargot](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/escargot.png) Escargot: 8, 0.5, consumption result: sea snail shell, recipe: 1 cooked sea snail, 1 bread
        * ![Snail Gratin](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/snail_gratin.png) Snail Gratin: 10, 0.7, consumption result: bowl, recipe: 1 bowl, 1 cooked sea snail, 1 milk bucket, 1 bread
        * ![Snail Soup](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/snail_soup.png) Snail Soup: 5, 0.5, consumption result: bowl, recipe: 1 bowl, 1 cooked sea snail, 1 milk bucket
        * ![Uni Sushi](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/uni_sushi.png) Uni Sushi: 4, 0.5, recipe: 1 raw uni, 1 dried kelp
        * ![Uni Chawanmushi](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/uni_chawanmushi.png) Uni Chawanmushi: 7, 0.7, consumption result: bowl, recipe: 1 bowl, 1 raw uni, 1 egg, 1 milk bucket, 1 mushroom (brown or red)
        * ![Uni Salad](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/uni_salad.png) Uni Salad: 5, 0.6, consumption result: bowl, recipe: 1 bowl, 1 raw uni, 1 sea lettuce, 1 beetroot
        * ![Baked Clam](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/baked_clam.png) Baked Clam: 8, 0.5, consumption result: clam shell, recipe: 1 cooked clam, 1 bread
        * ![Clam Strip](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/clam_strip.png) Clam Strip: 10, 0.6, recipe: 1 cooked clam, 1 egg, 1 milk bucket, 1 bread
        * ![Clam Chowder](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/clam_chowder.png) Clam Chowder: 10, 0.8, consumption result: bowl, recipe: 1 cooked clam, 1 bowl, 1 milk bucket, 1 baked potato
        * ![Oyster Rockefeller](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/oyster_rockefeller.png) Oyster Rockefeller: 8, 0.5, consumption result: oyster shell, recipe: 1 cooked oyster, 1 bread
        * ![Fried Oyster](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/fried_oyster.png) Fried Oyster: 10, 0.5, recipe: 1 cooked oyster, 1 bread, 1 egg, 1 milk bucket
        * ![Oyster Chowder](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/oyster_chowder.png) Oyster Chowder: 10, 0.8, consumption result: bowl, recipe: 1 bowl, 1 cooked oyster, 1 milk bucket, 1 baked potato
        * ![Stuffed Mussel](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/stuffed_mussel.png) Stuffed Mussel: 7, 0.5, consumption result: mussel shell, recipe: 1 cooked mussel, 1 bread
        * ![Mussel Soup](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/mussel_soup.png) Mussel Soup: 5, 0.5, consumption result: bowl, recipe: 1 bowl, 1 cooked mussel, 1 milk bucket
        * ![Moules Marinières](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/moules_marinieres.png) Moules Marinières: 10, 0.8, consumption result: bowl, recipe: 1 bowl, 3 cooked mussels, 1 milk bucket

* ![Sea Lettuce](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/sea_lettuce.png) **Sea Lettuce:**
   * As an item, can be eaten to provide 1 hunger and 0.1 saturation


## **Decorative Shellfish**

This mod adds a variety of "decorative shellfish" or items that serve mostly no other purpose than decoration. Though, some do serve some purpose as described below. These decorative shellfish items are as follows:
* There is one for every shellfish type
* ![Crayfish](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/crayfish.png) In terms of Crayfish, Lobsters, Crabs, Shrimp, and Sea Snails:
    * Crafted by combining 4 raw shellfish per the type, 4 cooked shellfish per the type, and a fish bucket (which can be of any fish type)
    * Requires a specific shape (assume R = raw crayfish, C = cooked crayfish, and F = fish bucket): <br>
        &nbsp; RCR <br>
        &nbsp; CFC <br>
        &nbsp; RCR
    * These serve no other purpose than mere decorative items
* ![Sea Urchin](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/sea_urchin.png) In terms of Sea Urchins, see [Food Items](https://github.com/Womp6/womps-shellfish-mod/wiki/Items#food-items) under Raw Shellfish as the decorative item for sea urchins is a food item
* ![Clam](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/clam_shell.png) In terms of Clams, Oysters, and Mussels:
    * Obtained by mining the sand / clay blocks containing these mobs that this mod adds
    * All of these serve to represent living entities as items, though they cannot be placed as entities
    * Can be crafted into raw versions of each


## **Spawn Eggs and Bucket Items**

![Crayfish Bucket](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/crayfish_bucket.png) As each shellfish along with Moss Balls can be picked up in a bucket, they each have a corresponding bucket item:
* Can be obtained by right clicking on the entity with a water bucket
* Stores variant, name data, etc.
* Displays real life species represented by the variant
* Can be replaced to respawn the living entity just as Minecraft fish buckets work

On top of that, each entity of this mod also has a corresponding spawn egg. These act the same as regular Minecraft spawn eggs.


## **Miscellaneous Items**

Along with all of the previously mentioned items, there are also some more miscellaneous items:

* ![Pearl](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/pearl.png) **Pearl:**
    * Drops from clams, oysters, and mussels
    * Can be used to craft a Reinforced Shellfish Trap with the following pattern, as well as act as a repair item for said trap (assume P = pearl, T = Shellfish Trap, and X = nothing) <br>
        &nbsp; XPX <br>
        &nbsp; PTP <br>
        &nbsp; XPX
    * Rare drop chance of 1%
    * Can be traded to a Shellfish Trapper for 1 emerald
    * Can be used as an armor trim material

* ![Shellfish Bait](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/shellfish_bait.png) **Shellfish Bait:**
    * Special bait item for all shellfish traps to lower the chances of junk and treasure and to increase the chance of catching a vegetarian crayfish (shrimp or sea snail)
    * Can only be obtained through level 1 trading with a Shellfish Trapper

* ![Dried Shellfish Bait](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/dried_shellfish_bait.png) **Dried Shellfish Bait:**
    * Special bait item for all shellfish traps to lower the chances of junk and treasure and to increase the chance of catching a carnivorous crayfish (crayfish, lobster, or crab)
    * Obtained by smelting, smoking, or campfire cooking Shellfish Bait

* **Block Items:**
    * Every block has a typical block item, though some are worth noting:
        * ![Water Lettuce](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/water_lettuce.png) Water Lettuce can only be placed on water
        * ![Sea Lettuce](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/item/sea_lettuce.png) Sea Lettuce is a food item (see the bottom of [Food Items](https://github.com/Womp6/womps-shellfish-mod/wiki/Items#food-items))
        * ![Reinforced Shellfish Trap](https://github.com/Womp6/womps-shellfish-mod/blob/fabric-1.20.1/src/main/resources/assets/shellfish/textures/block/reinforced_trap_front.png) All Shellfish Trap block items display their trap durability when hovered over in the inventory