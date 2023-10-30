With CraftTweaker running along side the mod you can add and remove recipes of the sifter.

### Recipes
To change recipes you must put them in a file ending with .zs in the scripts folder

```
import mods.mechanicalmachinery.SifterManager;

<recipetype:mechanicalmachinery:sifter>.addRecipe("test_1",
//This is what the results of the recipe are
[<item:minecraft:glowstone_dust> % 10],
//Input is the block you want sifting and the required mesh
[<item:minecraft:gravel>, <item:mechanicalmachinery:mesh>],
//Fluid is optional and the * amount is how much to consume when a recipe completes
<fluid:minecraft:lava> * 100,
//Processing is the processing speed and is also optional with a default of 100
200);
```