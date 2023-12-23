Welcome to the Dark Matter wiki!

<h2>
Pardon our mess! <br/>
The wiki is under construction. <br/>
More info and visual examples coming soon!
<h2/>

## Depending on Dark Matter

First, add JitPack to your repositories.

```groovy
repositories {
    maven {
        url 'https://jitpack.io'
    }
} 
```

The easiest way to go from here is to create a list of modules to depends on. Like this:

```groovy
dependencies {
    //other dependencies...

    //base is required by all modules.
    //Modules can depend on modules. Be sure to include all of their dependencies too!
    def dmModules = ["base", "minecraft"]
    for (final def module in dmModules) {
        modApi include("me.melontini.dark-matter:dark-matter-${module}:${project.dark_matter}")
    }

    //other dependencies...
}
```

!!! Base repackages MixinExtras !!!

You can find all the tags and modules here: https://jitpack.io/#me.melontini/dark-matter

If you're having timeout issues, be sure to add this to your gradle.properties. This is due to JitPack building artifacts on demand.

```properties
systemProp.org.gradle.internal.http.connectionTimeout=180000
systemProp.org.gradle.internal.http.socketTimeout=180000
```


## Modules

1. `base`: the base of Dark Matter. Required by all modules.
2. `analytics`: The base of analytics.
3. `analytics-crashes`: Event-like crashlytics. Requires `analytics`.
3. `analytics-mixpanel`: Basic analytics. Powered by Mixpanel. Requires `analytics`.
4. `content`: Content creation and registration. Requires `minecraft`.
5. `danger`: Features no one should use.
6. `enums`: Enum extension and other enum-related utils. Requires `minecraft`.
7. `glitter`: Draw special particles on-screen. Supports vanilla particles since 0.3.1. Requires `minecraft` and `mirage`.
8. `minecraft`: Random Minecraft Version dependent features. Also includes AWs.
9. `mirage`: Creates a fake ClientWorld instance. Requires `minecraft`.
10. `recipe-book`: Add new categories, sorting predicates etc. Requires `minecraft` and `enums`.

## Version support:

| Version | Status | Notes |
|---------|--------|-------|
|<=1.18.1|❌|Not planned|
|1.18.2|✅||
|1.19-1.19.1|❌|Not Planned|
|1.19.2|✅||
|1.19.3|🐞||
|1.19.4|🐞||
|1.20|❌|Move to 1.20.1|
|1.20.1|✅||
|1.20.x|❌||
|1.20.4|❌|Waiting for 1.20.5|

✅ - Maintained
🔄 - Supported
🐞 - Bug fixes only
❌ - Unsupported
