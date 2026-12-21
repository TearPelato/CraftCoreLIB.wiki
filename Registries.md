CraftCoreLIB implements his own system for custom registries for vanilla registries, creating a custom registry for your own things and the support for the new BuiltInClientRegistries from 26.4!

# Blocks Registries
```java
public class ModBlocks {

  //Example Block
   public static final ObjectRegistries<Block> EXAMPLE_BLOCK = ObjectRegistries.registerBlock(ResourceLocation.fromNameSpaceAndPath("example_block"),
            ()-> new Block(BlockBehaviour.Properties.of()));
   //Object Registries also supports registries for blocks without items or blocks with custom item!!!



  //The method we call to inizialize our class on the costructor loaderside
  public static void init() {}
}

```

# Items Registries
```java
public class ModItems{

  //Example Item
   public static final ObjectRegistries<Item> EXAMPLE_ITEM = ObjectRegistries.registerItem(ResourceLocation.fromNameSpaceAndPath("example_item"),
            ()-> new Item(new Item.Properties()));
   //Object Registries also supports registries for block items !!



  //The method we call to inizialize our class on the costructor loaderside
  public static void init() {}
}

```

# Creative Tab Registries
```java
public class ModCreativeTabs{

  public static final ObjectRegistries<CreativeModeTab> EXAMPLE_CREATIVE_TAB = ObjectRegistries.registerCreativeTab(ResourceLocation.fromNamespaceAndPath("example_Tab"),
            () -> CreativeModeTab.builder(CreativeModeTab.Row.TOP, 1)
                    .title(Component.translatable("creativetab.example_mod.example_tab"))
                    .icon(() -> new ItemStack(ModBlocks.EXAMPLE_BLOCK.get()))
                    .displayItems((parameters, output) -> {
                        output.accept(ModBlocks.EXAMPLE_BLOCK.get());
                        output.accept(ModItems.EXAMPLE_ITEM.get());
                        output.accept(Items.DIAMOND);
                        output.accept(Blocks.DIRT);
          
                    })

                    .build());



  //The method we call to inizialize our class on the costructor loaderside
  public static void init() {}
}

```
# Custom Registries
```java
  public class ModCustomRegistry {
      
//To populate this custom registry you have to create as first a cusotm registry like the vanilla ones for BuiltInRegistries, than to populate the supplier you have to use your own methods!!
    public static final ObjectRegistries<MyCustomRegistryType> MY_CUSTOM_REGISTRY = OBjectRegistries.registerCustom(ModRegistries.CUSTOM_REGISTRY, ResourceLocation.fromNamespaceAndPath("my_custom_Registry_id"), ()-> .....)


  public static void init() {}
}


```
and for the mod registries
```java

public class ModRegistries {
    // Create the same registry as vanilla code on BuiltInRegistry




}


```

