## Overview

This page will document all the relevant basic parts of SpoornPacks to help you get started on using the Java APIs.

### Gradle Setup

Add this to your `build.gradle`'s repositories block:

```
repositories {
    // Using Jitpack
    maven {
        url "https://jitpack.io"
        content { includeGroup "com.github.spoorn" }
    }
}
```

and add SpoornPacks in the dependency block:

```
dependencies {
    modImplementation 'com.github.spoorn:SpoornPacks:<version>'
}
```

The **version** should be one of the versions on the [Releases page](https://github.com/spoorn/SpoornPacks/releases)


## Interfaces

There are 3 interfaces you will be working with:

1. [ResourceGenerator](https://github.com/spoorn/SpoornPacks/blob/main/src/main/java/org/spoorn/spoornpacks/core/generator/ResourceGenerator.java)
2. [ResourceBuilder](https://github.com/spoorn/SpoornPacks/blob/main/src/main/java/org/spoorn/spoornpacks/api/ResourceBuilder.java)
3. [Resource](https://github.com/spoorn/SpoornPacks/blob/main/src/main/java/org/spoorn/spoornpacks/api/Resource.java)

### ResourceGenerator

This is a short Factory interface that takes in a **ResourceBuilder**, and outputs a **Resource**.  Each ResourceGenerator is tied to a single **namespace** or the **ModId**.  In most cases, you should only need one ResourceGenerator which you could statically initialize.

A ResourceGenerator is created via the [SpoornPacksRegistry](https://github.com/spoorn/SpoornPacks/blob/main/src/main/java/org/spoorn/spoornpacks/registry/SpoornPacksRegistry.java) factory:

```java
private static ResourceGenerator RESOURCE_GENERATOR = SpoornPacksRegistry.registerResource("mymodid");
```

and uses a ResourceBuilder to generate a Resource:

```java
ResourceBuilder resourceBuilder = ...
Resource resource = RESOURCE_GENERATOR.generate(resourceBuilder);
```


### ResourceBuilder

The ResourceBuilder is how you add resources you want to generate, such as various Blocks and Items.  For the most part, APIs in ResourceBuilder will take in a **Type** ([**BlockType**](https://github.com/spoorn/SpoornPacks/blob/main/src/main/java/org/spoorn/spoornpacks/type/BlockType.java) or [**ItemType**](https://github.com/spoorn/SpoornPacks/blob/main/src/main/java/org/spoorn/spoornpacks/type/ItemType.java)) enum that helps the resource generator with generating the necessary files (e.g. BlockType.LOG, BlockType.PLANKS, ItemType.PLANKS, etc.).  Every block also needs a **name**, or **ID** that will be concatenated with the ResourceGenerator's namespace to create the resource's Identifier _(\<namespace\>:\<name + type\>)_ under the hood.  The name can be defined per API call as a parameter for granular control, or set during creation of the ResourceBuilder as a **_defaultName_** parameter.  A mod would typically have 1 or 2 ResourceBuilders per "name".

ResourceBuilder is created using the ResourceFactory:

```java
ResourceBuilder resourceBuilder = ResourceFactory.create("mymodid", "default_name");
```

You can chain the various APIs for ResourceBuilder to add blocks, items, saplings, etc.

```java
// Add a bunch of block and item types with will use the set defaultName (e.g. "default_name_log", "default_name_planks")
resourceBuilder.addBlocks(BlockType.LOG, BlockType.WOOD, BlockType.PLANKS, BlockType.FENCE, BlockType.FENCE_GATE,
                            BlockType.LEAVES, BlockType.BUTTON, BlockType.SLAB, BlockType.PRESSURE_PLATE, BlockType.STAIRS,
                            BlockType.TRAPDOOR, BlockType.DOOR, BlockType.CRAFTING_TABLE, BlockType.STRIPPED_LOG, BlockType.STRIPPED_WOOD)
               .addItems(ItemType.LOG, ItemType.WOOD, ItemType.PLANKS, ItemType.FENCE, ItemType.FENCE_GATE,
                            ItemType.LEAVES, ItemType.BUTTON, ItemType.SLAB, ItemType.PRESSURE_PLATE, ItemType.STAIRS,
                            ItemType.TRAPDOOR, ItemType.DOOR, ItemType.CRAFTING_TABLE, ItemType.BOAT, ItemType.STRIPPED_LOG, ItemType.STRIPPED_WOOD)
// Also add Blocks for another name "other_name"
               .addBlock(BlockType.LEAVES, "other_name").addItem(ItemType.LEAVES, "other_name")
// Add leaves that drop a particular sapling other than the default of the same name
               .addLeavesWithSaplingOverride("other_name", "default_name").addItem(ItemType.LEAVES, "other_name")
// Add a sapling with their ConfiguredFeatures (more details in the Saplings section)
               .addSapling(<your ConfiguredFeature>).addItem(ItemType.SAPLING)

```

If you want all your resources to be in the same ItemGroup (i.e. same Creative Tab), the ResourceFactory can be used to supply your ItemGroup:

```java
private static final ItemGroup ITEM_GROUP = FabricItemGroupBuilder.build(
        new Identifier("mymodid", "general"),
        // Second parameter is any full item name to use as the creative tab icon
        ResourceFactory.fetchItemGroupSupplierFromBlock("mymodid, "oak_sapling")  
);

...

ResourceBuilder resourceBuilder = ResourceFactory.create("mymodid", "default_name", ITEM_GROUP);
```

And then the magical part, generating those resources:

```java
Resource resource = RESOURCE_GENERATOR.generate(resourceBuilder);
```

**Note**: The basic setup will generate resources on the basis of a **namespace** and **name**, meaning if you generate certain blocks under a particular namespace and name, it will base the recipes, tags, models, etc. on the standard variant of the same.  For example, if you generate a Crafting Table with resource namespace "mymodid" and name "acacia", the recipe generated for the crafting table will use "mymodid:acacia_planks" for crafting "mymodid:acacia_crafting_table".  More customizable APIs for fine tuning these values are in development

### Resource

Once you call generate() using the ResourceGenerator and ResourceBuilder, you get a Resource object as the output.  The Resource object simply gives you access to the Blocks and Items that were created for you, based on the Block/ItemType and the **name**:

```java
Resource resource = RESOURCE_GENERATOR.generate(resourceBuilder);

Optional<Block> logBlock = resource.getBlock(BlockType.LOG, "default_name");
Optional<Block> otherLogBlock = resource.getBlock(BlockType.LOG, "other_name");
Optional<Item> logItem = resource.getItem(ItemType.LOG, "default_name");
Optional<Block> planksBlock = resource.getBlock(BlockType.PLANKS, "default_name");
```

## Lang and Textures

Now, all you need to do is provide the Lang translation file and Texture images for your resources.  Both are at their standard locations.

Lang file is at `src/main/resources/assets/<modid>/lang/en_us.json` (or other Locales)

Texture images are at `src/main/resources/assets/<modid>/textures/<block|item|entity/boat|etc.>`

You can check the vanilla code for specific directories for either, or examples of the lang file.  The specific subcategories on the right will also detail exactly what needs to be done for different resource types.

Example lang file from my own [mod](https://www.curseforge.com/minecraft/mc-mods/pink):

```json
{
  "biome.spoornpink.kiko_forest" : "Kiko Forest",
  "block.spoornpink.pink_blossom_log" : "Pink Blossom Log",
  "block.spoornpink.stripped_pink_blossom_log" : "Stripped Pink Blossom Log",
  "block.spoornpink.pink_blossom_wood" : "Pink Blossom Wood",
  "block.spoornpink.stripped_pink_blossom_wood" : "Stripped Pink Blossom Wood",
  "block.spoornpink.pink_blossom_pressure_plate" : "Pink Blossom Pressure Plate",
  "block.spoornpink.pink_blossom_button" : "Pink Blossom Button",
  "block.spoornpink.pink_blossom_leaves" : "Pink Blossom Leaves",
  "block.spoornpink.pink_blossom_sapling" : "Pink Blossom Sapling",
  "block.spoornpink.potted_pink_blossom_sapling" : "Potted Pink Blossom Sapling",
  "block.spoornpink.pink_blossom_planks" : "Pink Blossom Planks",
  "block.spoornpink.pink_blossom_slab" : "Pink Blossom Slab",
  "block.spoornpink.pink_blossom_stairs" : "Pink Blossom Stairs",
  "block.spoornpink.pink_blossom_door" : "Pink Blossom Door",
  "block.spoornpink.pink_blossom_fence" : "Pink Blossom Fence",
  "block.spoornpink.pink_blossom_fence_gate" : "Pink Blossom Fence Gate",
  "block.spoornpink.pink_blossom_trapdoor" : "Pink Blossom Trapdoor",
  "block.spoornpink.dark_pink_blossom_leaves" : "Dark Pink Blossom Leaves",
  "item.spoornpink.pink_blossom_boat" : "Pink Blossom Boat",
  "block.spoornpink.pink_blossom_crafting_table" : "Pink Blossom Crafting Table",
  "itemGroup.spoornpink.general" : "Cute is Pink"
}
```


## Conclusion

That's it!  That's all you need if you just want to add Blocks or Items to the game using the default resource configurations that vanilla uses for the Block/Item types.  If you want to understand more on specific parts of the resource generation pipeline - such as where the resource files are and how they are generated - or how you could customize particular blocks, you can continue browsing through other pages on the right.

For specific examples on certain Block or Item types, see the other sections on the right as well.

This is still a WIP mod.  If there are certain blocks that you would like an API for, or other features that would help make your modding easier, please let me know by submitting a new [Issue](https://github.com/spoorn/SpoornPacks/issues/new/choose) or upvoting any existing ones, or create the pull request yourself!  If you find any bugs, please do the same.