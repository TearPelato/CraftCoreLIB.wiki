CraftCoreLIB implements his own system for custom registries for vanilla registries, creating a custom registry for your own things and the support for the new BuiltInClientRegistries from 26.4!

# Blocks Registries
```java
public class ModBlocks {

  //Example Block
   public static final ObjectRegistries<Block> EXAMPLE_BLOCK = ObjectRegistries.registerBlock(ResourceLocation.fromNameSpaceAndPath("example_block"),
            ()-> new Block(BlockBehaviour.Properties.of()));
   //Object Registries also supports registries for blocks without items or blocks with custom item!!!



  //The method we call to inizialize our class on the costructor loaderside
  public static void init(){}
}

```
