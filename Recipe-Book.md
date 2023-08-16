This page covers the Recipe Book module of Dark Matter.

> This module requires `enums` and `minecraft`

Recipe Book allows you to create new recipe book categories and groups, modify existing ones, add new recipe predicates, and also patches the recipe book to allow multiple pages of groups.

## RecipeBookHelper

The RecipeBookHelper class provides utility methods for managing recipe book categories and groups.

Example usage:

In the main mod initializer.

```java
public class CoolMod implements ModInitializer {
    public static final RecipeBookCategory COOKING_POT = RecipeBookHelper.createCategory(new Identifier("modid", "cooking_pot"));
    @Override
    public void onInitialize() {
    }
}
```

In the client mod initializer.

```java
public class CoolModClient implements ClientModInitializer {
    public static final RecipeBookGroup COOKING_POT_SEARCH = RecipeBookHelper.createGroup(new Identifier("modid", "cooking_pot/search"), Items.COMPASS.getDefaultStack());
    public static final RecipeBookGroup COOKING_POT_MAIN = RecipeBookHelper.createGroup(new Identifier("modid", "cooking_pot/main"), Items.BEETROOT_SOUP.getDefaultStack());

    @Override
    public void onInitializeClient() {
        RecipeBookHelper.addRecipePredicate(RecipeTypes.COOKING_RECIPE_SERIALIZER, recipe -> COOKING_POT_MAIN);
        RecipeBookHelper.addToGetGroups(CoolMod.COOKING_POT, Lists.newArrayList(COOKING_POT_SEARCH, COOKING_POT_MAIN));
        RecipeBookHelper.addToSearchMap(COOKING_POT_SEARCH, Lists.newArrayList(COOKING_POT_MAIN));
    }
}
```

## Patches

The module also patches the recipe book widget to allow more than 6 categories via pages. This is similar to what Fabric API does with item groups.

Another thing this module does is convert immutable lists/maps to mutable counterparts. This allows you to add new groups to vanilla categories.

See those patches in action with [Recipe Book is Pain](https://modrinth.com/mod/rbip). All versions from 1.19.2+ use Dark Matter.