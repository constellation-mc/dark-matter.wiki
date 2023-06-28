Welcome to the Dark Matter wiki!

## Depending on Dark Matter

First, add JitPack to your repositories.

```groovy
repositories {
    maven {
        url 'https://jitpack.io'
    }
} 
```

and then

```groovy
dependencies {
    //other dependencies...

    //dark-matter-base is required by all modules.
    modImplementation include("me.melontini.dark-matter:dark-matter-base:${project.dark_matter}")
    //or com.github.melontini.dark-matter

    //if you need dark-matter-recipe-book, you also have to include its dependencies.
    //such as dark-matter-enums
    modImplementation include("me.melontini.dark-matter:dark-matter-recipe-book:${project.dark_matter}")
    modImplementation include("me.melontini.dark-matter:dark-matter-enums:${project.dark_matter}")

    //alternatively, you can include all modules like this:
    modImplementation include("me.melontini.dark-matter:dark-matter:${project.dark_matter}")

    //other dependencies...
}
```

You can find all the tags and modules here: https://jitpack.io/#me.melontini/dark-matter

If you're having timeout issues, be sure to add this to your gradle.properties. This is due to JitPack building artifacts on demand.

```properties
systemProp.org.gradle.internal.http.connectionTimeout=180000
systemProp.org.gradle.internal.http.socketTimeout=180000
```


## Modules

1. `dark-matter-base`: the base of Dark Matter. Required by all modules.
2. `dark-matter-analytics`: The base of analytics.
3. `dark-matter-analytics-mixpanel`: Basic analytics. Powered by Mixpanel. Requires `analytics`.
4. `dark-matter-content`: Content creation and registration. Requires `minecraft`.
5. `dark-matter-danger`: Features no one should use.
6. `dark-matter-enums`: Enum extension and other enum-related utils. Requires `minecraft`.
7. `dark-matter-glitter`: Draw special particles on-screen. Supports vanilla particles since 0.3.1. Requires `minecraft` and `mirage`.
8. `dark-matter-minecraft`: Random Minecraft Version dependent features. Also includes AWs.
9. `dark-matter-mirage`: Creates a fake ClientWorld instance. Requires `minecraft`.
10. `dark-matter-recipe-book`: Add new categories, sorting predicates etc. Requires `minecraft` and `enums`.

## Version support:

| Version | Status | Plans |
|---------|--------|-------|
|<=1.18.1|❌|Not planned|
|1.18.2|✅||
|1.19-1.19.1|❌|Not Planned|
|1.19.2|✅||
|1.19.3|✅||
|1.19.4|🔄||
|1.20|🔄||

✅ - Maintained
🔄 - Supported
🐞 - Bug fixes only
❌ - Unsupported
