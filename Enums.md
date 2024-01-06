This page covers the Enums module of Dark Matter.

## ExtendableEnum

ExtendableEnum is an interface implemented on enums which can be extended using this module.

As of 3.0.0 Dark Matter patches:
- _RecipeBookCategory_
- Rarity
- Formatting
- BoatEntity.Type
- AbstractMinecartEntity.Type
- _RecipeBookGroup_
- EnchantmentTarget
- Raid.Member

> [!TIP]
> It's better to use [Recipe Book](https://github.com/melontini/dark-matter/wiki/Recipe-Book) to extend _RecipeBookCategory_ and _RecipeBookGroup_.

**EnumWrapper** provides proper constructor types and checks for enums. For example, instead of calling:

```java
EnchantmentTarget.values()[0].dark_matter$extend("ENUM_NAME", new Object[]{((Predicate<Item>) item -> isAllowed(item))});
```

You can call:

```java
EnumWrapper.EnchantmentTarget.extend("ENUM_NAME", item -> isAllowed(item))
```

> [!NOTE]
> This terrible hack may be fixed once either [this PR](https://github.com/FabricMC/fabric-loom/pull/750) is merged, or [this issue](https://github.com/FabricMC/fabric-loom/issues/597) is resolved.

## EnumUtils

**EnumUtils** contains experimental and "should probably be in `impl`" utils.

***
### `extendByReflecting()`

This is an experimental method, which attempts to extend enums using reflection, handles and Unsafe. Stability of this method is questionable.

***
### `clearEnumCache()` and `callEnumInvoker()`

Those methods are not useful, unless you're trying to transform enums yourself.

> [!WARNING]
> It is **a lot** safer to extend enums using [ASM](https://github.com/Chocohead/Fabric-ASM) or [Mixins](https://gist.github.com/LlamaLad7/0b553d5ae04e4eb44d3a1e8558be9151).
> Those methods do not require acessing private `java.lang` fields.

