CraftCoreLIB also implements a custom config system that integrates with neoforge config screen and a compat with forge config bacport on fabric!!

# Registries
```java
public class Configs {

    //Configs declarations -> all the configs you have must be declared here
    public static final ConfigValue<Boolean> check;
    public static final ConfigValue<Integer> integer;

    //Config Builder -> Creating a new ConfigBuilder with you MODID with the target of configs: CLIENT,COMMON, SERVER
    public static final ConfigBuilder BUILDER = new ConfigBuilder("mod_id", ConfigType.CLIENT);
    
    //Register -> with a static method, using the builder to register all the configs, configs categories and more
    static {
        //Method Start -> creating a category
        BUILDER.start("category1");
        //Defining the comment, the name and the type of the config, int, boolean, enum, long, string, even custom configs!!
        check = BUILDER.comment("checker").defineBoolean("check", true);
        //Method End -> closing a category
        BUILDER.end();

        BUILDER.start("integer");
        // Creating an Int config with a default value with the range
        integer = BUILDER.defineInt("integer",5,0,10);
        BUILDER.end();

    }

    //Entrypoint initialization
    public static void init() {
        // Building categories with configs
        BUILDER.build();
    }
}

```

You can also create a unic mathod init with the Categories creation and configs declaration and the BUILDER.build() at the end, but you have to change the configs from static final to final, check how [BetterDeco](https://github.com/TearPelato/BetterDeco-Muliloader/blob/1.21.1/Dev/common/src/main/java/net/tearpelato/better_deco/ModConfigs.java) implements it 