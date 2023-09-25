This page covers the Config module of Dark Matter.

The Config module **does not** provide any screen generation. You can use Cloth Config, similar to [Andromeda](https://github.com/melontini/andromeda/blob/423a99a3dad7ccc606653ee3828bfa1f92756312/src/main/java/me/melontini/andromeda/client/config/AutoConfigScreen.java#L82-L107).

## ConfigBuilder

The config builder is used to define ConfigManager options. You can create a new instance using `ConfigBuilder#create(Class, ModContainer, String)`.

***
### `constructor(Supplier<T>)`

Allows to build the config directly, instead of using reflection. Will fall back to reflection if not provided.

```java
        .constructor(MyConfig::new)
        // or
        .constructor(() -> new MyConfig("Something"))
```

***
### `fixups(Consumer<FixupsBuilder>)`

Allows you to add new fix-ups. A fix-up is a function that gets a holder with the config JsonObject, the requested JsonElement, and the key, and returns a boolean reflecting whether the function changed the config. Should be used to migrate values after some kind of update.

Example from Andromeda that automatically enables `enableBedExplosionPower` if `bedExplosionPower` is different from the default:

```java
        builder.add("bedExplosionPower", (holder) -> {
            if (!holder.config().has("enableBedExplosionPower") && holder.value() instanceof JsonPrimitive p) {
                if (p.getAsFloat() != 5.0F) {
                    holder.config().addProperty("enableBedExplosionPower", true);
                    return true;
                }
            }
            return false;
        });
```

**It's also possible to use the `{modid}:config/{config}/fixups` entrypoint!**

***
### `redirects(Consumer<RedirectsBuilder>)`

Allows you to add new redirects. Redirects are used for reflective access. For example:

If you redirect `enableOption` to `option.enable`, all the request will be redirected to this function.

```java
    configManager.get("enableOption") //throws NoSuchFieldException
```

```java
    builder.add("enableOption", "option.enable")

    configManager.get("enableOption") //returns false
```

**It's also possible to use the `{modid}:config/{config}/redirects` entrypoint!**

***
### `getter(Getter<T>)` and `setter(Setter<T>)`

Used for reflective access. Usually, there's no need to set these.

***
### `gson(Gson)`

Provide a custom Gson instance.

***
### `processors(Consumer<OptionProcessorRegistry<T>>)`

Allows registering new OptionProcessors. An OptionProcessor is a function which is can forcefully set a config option at every save of the config. A processor ID must be provided in the `modid:processor` format.

Example from Andromeda:

```java
        registry.register("andromeda:iceberg", config -> {
            if (testModVersion("minecraft", ">=1.20") &&
                    testModVersion("iceberg", "<1.1.13")) {
                return Map.of(
                        "tooltipNotName", false,
                        "itemFrameTooltips", false
                );
            }
            return null;
        });
```

**It's also possible to use the `{modid}:config/{config}/processors` entrypoint!**

Processors can also be provided using `fabric.mod.json`'s custom block! Only primitive types (Strings, numbers, booleans, chars) are supported!

```json
    "{modid}:config/{config}": [
      {
        "mods": {
          "minecraft": ">=1.20",
          "otherMod": ">0.6.8"
        },
        "values": {
          "option.enable": false
        }
      }
    ]
```

***
### `scanner(ConfigClassScanner)`

Provide an **additional** class scanner.

```java
        builder.scanner((cls, currentField, parentString, recursive, fieldRefView) -> {
            // Do whatever
        })
```