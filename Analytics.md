This page covers Analytics and Mixpanel Analytics modules of Dark Matter.

# Analytics

The Analytics module itself is pretty bare-bones. It features the props enum, abstract message handler and the Analytics class itself, which generates a unique UUID and reads if the user wants their data to be collected.

## Analytics

Allows getting the unique instance ID and their tracking preference. If the user opted-out of tracking, their UUID will be replaced by 0.

The user config is stored in `dark-matter/analytics.json`. (pre-0.7.0 `dark-matter/analytics.properties`)

***
### `getUUID()` and `getUUIDString()`

Returns the unique ID of the current instance. The ID is generated using `UUID.randomUUID()` and is not taken from any accounts or other data. If the system is disabled, a UUID of 0 is returned.

***
### `isEnabled()` and `handleCrashes()`

Returns the current state of the system based on user config.

## MessageHandler

Classes extending MessageHandler must implement the protected `sendInternal` method. When implementing `sendInternal` it is really recommended to check the Analytics.isEnabled() state. It's not required, since public methods already check that themselves.

If your analytics backend accepts special props, for example Mixpanel's `$os` or `mp_country_code`, you should override `getPropName` to return appropriate names.

The class also provides an executor service to avoid projects having to create their own.

## Prop

Prop is a simple enum with value suppliers. It's meant to be used to quickly attach common props.

As of 0.8.0 the following props are available:

* OS. Returns `System.getProperty("os.name")`
* OS arch. Returns `System.getProperty("os.arch")`
* OS version. Returns `System.getProperty("os.version")`
* Country code. Returns `Locale.getDefault().getCountry()`
* Timezone. Returns `ZoneId.systemDefault().toString()`
* Java version. Returns `System.getProperty("java.version")`
* Environment. Returns `FabricLoader.getInstance().getEnvironmentType().toString().toLowerCase()`
* Minecraft version. Returns `FabricLoader.getInstance().getModContainer("minecraft").orElseThrow().getMetadata().getVersion().getFriendlyString()`

# Crashlytics

A simple event-like handler for crashes.

## Crashlytics

This class allows you to register your handler.

```java
        Crashlytics.addHandler("[Unique handler ID]", (report, cause, latestLog, envType) -> {
            /* should the crash be handled */
        }, (report, cause, latestLog, envType) -> {
            /* Handle the crash report */
        });
```

## Uploader

An uploading util. Currently, allows uploading to https://mclo.gs/

```java
        Crashlytics.addHandler("[Unique handler ID]", (report, cause, latestLog, envType) -> {
            /* should the crash be handled */
        }, (report, cause, latestLog, envType) -> {
            String url = Uploader.uploadToMclo_gs(latestLog);
            /* send the url to your analytics backend/webhook/whatever */
        });
```

# Mixpanel Analytics

This module and class allows sending data to Mixpanel.

To create a message handler, you need to call `MixpanelAnalytics.init()` with your project token and a boolean to choose if your project is based in EU.

This class also provides a simple utility method called `attachProp`, for quickly attaching the aforementioned props to your requests, and a static version of `getPropName` from the MessageHandler.

Here's an example based on Andromeda of how you can send version stats:

```java
        HANDLER.send(mixpanel -> {
           JsonObject object = new JsonObject();//We use GSON for properties.
           object.addProperty("mod_version", FabricLoader.getInstance().getModContainer(Andromeda.MODID).orElseThrow().getMetadata().getVersion().getFriendlyString());
           mixpanel.set(Analytics.getUUIDString(), MixpanelAnalytics.attachProps(object, Prop.MINECRAFT_VERSION));
        });
```