So you probably came here to find out how to use the crafttweakable agglomeration plate!

# Features

Botania Tweaks replaces the agglomeration plate block and tile entity with its own versions using a registry replacement. This custom version can read custom recipes defined in ZenScript.

Pack authors can tweak the recipe's inputs, outputs, and mana cost. Additionally, they can choose a different multiblock to go under the plate (not just the livingrock/lapis checkerboard), and can optionally choose for those multiblock components to be replaced with another block upon completing the recipe, or consumed. They can even change the colors of the particle effect! *TODO actually add that shhH*

# Use

There's two ways to use it - the method way, which is the recommended way for very simple recipes, and the companion object way, which is the best way to do very complex recipes, such as recipes with a custom multiblock.

In order to use either way, you'll first have to import the Agglomeration class into your script.

    import mods.botaniatweaks.Agglomeration;

## The method way

There's just one method you need to call - `Agglomeration.addRecipe`. This method takes eleven (!) arguments, all but two of which are optional. Here they are, in order.

| Argument | Default Value | Type | Function |
| -------- | -------- | ---- | -------- |
| `output` | *(required)* | `IItemStack` | The recipe's output. |
| `inputs` | *(required)* | `IIngredient[]` | The recipe's inputs; the items you put on the plate. |
| `manaCost` | `500,000` | `int` | How much mana this recipe costs; the default is equivalent to terrasteel. |
| `color1` | \<TODO fill out\> | `int` | Particle color at the start of the recipe (0xRRGGBB format) |
| `color2` | \<TODO fill out\> | `int` | Particle color at the end of the recipe (0xRRGGBB format) |
| `center` | `<botania:livingrock>` | `IIngredient` | The blockstate that's directly under the plate. |
| `edge` | `<minecraft:lapis_block>` | `IIngredient` | The blockstate under the four edges of the plate. |
| `corner` | `<botania:livingrock>` | `IIngredient` | The blockstate that's at the four corners of the plate. |
| `centerReplace` | `null` | `IIngredient` | Upon completing the recipe, this block will replace the center of the multiblock. If `null` (the default value), nothing will be replaced. |
| `edgeReplace` | `null` | `IIngredient` | Ditto, but for the four edges. |
| `cornerReplace` | `null` | `IIngredient` | Ditto, but for the four corners. |

Note that if you specify `center`, you must also specify `edge` and `corner`, i.e. you have to define the whole multiblock, or leave it as default.

There's also `Agglomeration.removeRecipe`, with all of the same arguments.

### Samples

    //Add apple-and-potato to cake recipe, consuming half a mana pool.
    Agglomeration.addRecipe(<minecraft:cake>, [<minecraft:apple>, <minecraft:potato>] as IIngredient[]);
    
    //Add a very cheap recipe.
    Agglomeration.addRecipe(<minecraft:stone>, [<minecraft:cobblestone>] as IIngredient[], 500);
    
    //TODO add more examples blah blah

## The companion object way

11 method arguments is a lot to keep track of, so you may wish to use the `AgglomerationRecipe` and `AgglomerationMultiblock` helper classes to organize your script a bit better.

### `AgglomerationRecipe`

Import this class with `import mods.botaniatweaks.AgglomerationRecipe;`.

Its constructor is `AgglomerationRecipe.create()`.

#### Fields

| Name | Default Value | Type | Desc |
| ---- | ------------- | ---- | ---- |
| `output` | `null` | `IItemStack` | The recipe's output. |
| `inputs` | `null` | `IIngredient[]` | The recipe's inputs. |
| `manaCost` | `500,000` | `int` | How much mana is consumed. |
| `color1` | \<TODO once nailed down\> | `int` | Particle color at the start of the recipe (0xRRGGBB format) |
| `color2` | \<TODO once nailed down\> | `int` | Particle color at the end of the recipe (0xRRGGBB format) |
| `multiblock` | *its own default* | `AgglomerationMultiblock` | This recipe's multiblock, see below |

#### Methods

There are six methods. They are all setters with the same name as the fields, and they all return the modified `AgglomerationRecipe`. Purely for method chaining convenience - so you can do `AgglomerationRecipe.create().output(<minecraft:stone>).inputs( ...` sorts of things.

### `AgglomerationMultiblock`

Import this class with `import mods.botaniatweaks.AgglomerationMultiblock;`.

Its constructor is `AgglomerationMultiblock.create()`.

#### Fields

| Name | Default Value | Type | Desc |
| ---- | ------------- | ---- | ---- |
| `center` | `<botania:livingrock>` | `IIngredient` | The block under the agglomeration plate. |
| `edge` | `<minecraft:lapis_block>` | `IIngredient` | The block at the four sides of the agglomeration plate. |
| `corner` | `<botania:livingrock>` | `IIngredient` | The block at the four corners of the agglomeration plate. |
| `centerReplace` | `null` | `IIngredient` | If non-null, the block under the plate is replaced with this block when crafting completes. |
| `edgeReplace` | `null` | `IIngredient` | Ditto, for the edges. |
| `cornerReplace` | `null` | `IIngredient` | Ditto, for the corners. |

#### Methods

There's six chainable setters for each field, just like `AgglomerationRecipe`, if you prefer to use those.

There are also some other chainable methods, mostly created as shorthand for common operations:

| Name | Signature | Desc |
| ---- | ------------------------- | ---- |
| `all` | `(IIngredient all)` | Sets all nine blocks of the multiblock to this block. |
| `checker` | `(IIngredient five, IIngredient four)` | Sets the center and corners of the multiblock to `five`, and the edges to `four`. For example, the vanilla agglomeration multiblock could be defined as `checker(<botania:livingrock>, <minecraft:lapis_block>);` |
| `allReplace` | `(IIngredient allReplace)` | Same as `all`, but sets the replacement blocks. |
| `checkerReplace` | `(IIngredient fiveReplace, IIngredient fourReplace)` | Same as `checker`, but sets the replacement blocks. |
| `consumeCenter` | `()` | Same as `centerReplace(<minecraft:air>)`; causes the center block of the multiblock to be erased when crafting finishes. |
| `consumeEdge` | `()` | Ditto, for the edge. |
| `consumeCorner` | `()` | Take a guess. |

### That's great but what do I do with these classes

Build your preferred recipe using those above classes. Note that you can re-use `AgglomerationMultiblock` classes, if you want multiple recipes with the same multiblock.

Then just call `Agglomeration.addRecipe` with your `AgglomerationRecipe` as its only argument. `removeRecipe` also works.

# Anything else?

You might also be interested in `Agglomeration.removeDefaultRecipe`, which conveniently removes the default manapearl/diamond/steel-to-terrasteel recipe with just one zero-argument call.

The Java-side implementation of all of this Crafttweaker stuff is located at `quaternary.botaniatweaks.compat.crafttweaker.CTAgglomeration`.