This page covers the Config module of Dark Matter.

The Config module **does not** provide any screen generation. You can use Cloth Config, similar to [Andromeda](https://github.com/melontini/andromeda/blob/423a99a3dad7ccc606653ee3828bfa1f92756312/src/main/java/me/melontini/andromeda/client/config/AutoConfigScreen.java#L82-L107).

## ConfigBuilder

The config builder is used to define ConfigManager options. You can create a new instance using `ConfigBuilder#create(Class, ModContainer, String)`.

***
### `constructor()`

Allows to build the config directly, instead of using reflection. Will fall back to reflection if not provided.

```java
        .constructor(MyConfig::new)
        // or
        .constructor(() -> new MyConfig("Something"))
```

***
### `serializer()`

See [ConfigSerializer](https://github.com/melontini/dark-matter/wiki/Config#configserializer)

***
### `redirects()`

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
### `getter()` and `setter()`

Used for reflective access. Usually, there's no need to set these.

***
### `processors()`

Allows registering new OptionProcessors. An OptionProcessor is a function which can forcefully set a config option at every config save. A processor ID must be provided in the `modid:processor` format.

Example from Andromeda:

```java
        registry.register("andromeda:iceberg", manager -> {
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
### `scanner()`

Provide an **additional** class scanner.

```java
        builder.scanner((cls, currentField, parentString, recursive, fieldRefView) -> {
            // Do whatever
        })
```

## ConfigSerializer

ConfigSerializer is an interface used to save and load the config. By default, `GsonSerializer` is provided.

### GsonSerializer

Loads your config using Google's GSON. An instance can be obtained from `GsonSerializers` where you can pass a custom GSON instance and custom Fixups.

Used by default. Can also be added using:

```java
        .serializer(manager -> GsonSerializers.create(manager, FixupsBuilder.create()
              .add("smth", holder -> false)
              .build()))
```

### Fixups

A fix-up is a function that gets a holder with the config JsonObject, the requested JsonElement, and the key, and returns a boolean reflecting whether the function changed the config. Should be used to migrate values after some kind of update.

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