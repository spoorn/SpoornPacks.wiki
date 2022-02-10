# Overview

If the default resource file generation does not fit your needs, below will document some ways for you to control the resources generated with any customizations.


## Custom ResourceProvider

The ResourceBuilder has an API to add a custom [ResourceProvider](https://github.com/spoorn/SpoornPacks/blob/main/src/main/java/org/spoorn/spoornpacks/provider/ResourceProvider.java) for any added resource.  This allows full control over the `.json` file generated for a particular resource.

First, there is a [ResourceType](https://github.com/spoorn/SpoornPacks/blob/main/src/main/java/org/spoorn/spoornpacks/type/ResourceType.java) enum which contains all the resource types you can override with custom json.

```java
public enum ResourceType {
    BLOCKSTATE,  /* assets/mymodid/blockstates */
    BLOCK_MODEL,  /* assets/mymodid/models/block*/
    ITEM_MODEL,  /* assets/mymodid/models/item */
    BLOCK_LOOT_TABLE,  /* data/mymodid/loot_tables/blocks*/
    RECIPE;  /* data/mymodid/recipes*/
}
```

You will need to implement the [ResourceProvider](https://github.com/spoorn/SpoornPacks/blob/main/src/main/java/org/spoorn/spoornpacks/provider/ResourceProvider.java) class.  The interface as a `getJson()` method which returns a Jackson [ObjectNode](https://fasterxml.github.io/jackson-databind/javadoc/2.13/com/fasterxml/jackson/databind/node/ObjectNode.html).  You can see examples on how to construct Json as an ObjectNode in any of the Builder files in [this directory](https://github.com/spoorn/SpoornPacks/tree/main/src/main/java/org/spoorn/spoornpacks/provider).

Then use the **addCustomResourceProvider()** API on a ResourceBuilder to register your custom ResourceProvider for a particular resource:

```java
ResourceBuilder rb = ResourceFactory.create("mymodid", defaultName, itemGroup)
    ...
    // This will override the recipe .json file for "mymodid:stripped_red_blossom_wood" using YourCustomResourceProvider.getJson()'s output
    .addCustomResourceProvider("stripped_red_blossom_wood", ResourceType.RECIPE, new YourCustomResourceProvider());
```