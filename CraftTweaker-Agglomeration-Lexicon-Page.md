You might want to add Lexicon pages for your custom agglomeration recipes.

If you are familiar with ModTweaker's [lexicon pages](http://crafttweaker.readthedocs.io/en/latest/#Mods/Modtweaker/Botania/Lexicon/), it's almost the same format.

The class of interest here is `mods.botaniatweaks.AgglomerationPage`. It has one method - `add` - with two overloads.

The first three arguments are the exact same as ModTweaker's `addXxxxxPage` methods:

| Argument | Type | Function |
| -------- | ---- | -------- |
| `unlocalizedName` | `String` | The unlocalized name, it will be translated and displayed underneath the recipe. |
| `entry` | `String` | The unlocalized name of the Botania lexicon entry that this page will be a part of. |
| `pageNumber` | `int` | The page number of the page that will immediately precede this page. |

For the final argument, you can either just pass in an AgglomerationRecipe:

| Argument | Type | Function |
| -------- | ---- | -------- |
| `recipe` | `AgglomerationRecipe` | The recipe that will be displayed on this page |

or you can just spell out all of the parameters, just like in `Agglomeration.addRecipe`. It's a giant table so I will not repeat it here, please read the CraftTweaker Agglomeration page for more details.

### Example

```
var coolRecipe = AgglomerationRecipe.create();
coolRecipe.inputs = [<minecraft:stone>, <minecraft:cobblestone>] as IIngredient[];
coolRecipe.output = <minecraft:potato>;

mods.botaniatweaks.AgglomerationPage.add("some.unlocalized.name", "botania.entry.terrasteel", 3, coolRecipe);

mods.botaniatweaks.AgglomerationPage.add("some.other.unlocalized.name", "botania.entry.terrasteel", 3, <minecraft:cake>, [<minecraft:stone>, <minecraft:apple>] as IIngredient[]);
//This last one doesn't actually work but i think it's a zenscript bug or some shit 
```