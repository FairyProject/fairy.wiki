## Starting a Project
Since Fairy requires Gradle as build tool to work, You will first need to create a new Gradle Project.

Normally your IDE should including something to create a fresh new Gradle Project, But if you don't, you can check [Gradle's official documentation](https://docs.gradle.org/current/samples/sample_building_java_libraries.html) on how to build a fresh gradle project.

## Gradle Plugin ![](https://img.shields.io/gradle-plugin-portal/v/io.fairyproject?label=Plugin)
After having a fresh Gradle project, you will need to configure [Fairy gradle plugin](https://plugins.gradle.org/plugin/io.fairyproject)

Adding Fairy plugin to your project `build.gradle` file:
```gradle
plugins {
    id "java" // Java is necessary plugin since it's java project, add it if you don't have it
    id "io.fairyproject" version "VERSION"
}
```

`io.fairyproject` is the plugin tag for gradle portal, `VERSION` should be replaced as the latest version you found from above.

## Configuring
After setting up gradle plugin, now we want to configure the plugin to fit your plugin structure.

> If you are using InteliJ, Before configuring, reload Gradle would be suggested. Since InteliJ caches plugin data, and requires reload so InteliJ can read our plugins.

Adding an extension into your `build.gradle` file:
```gradle
fairy {
}
```

This is the extension that includes most of fairy details, Now you can add properties into it.

* `name` - The name of the plugin/application.
* `fairyPlatforms` - The platforms that this plugin/application will be included.
  * Uses `platform("PLATFORM")` to add specific platforms. (ex: `platform("bukkit")`)
* `mainPackage` - The main package of the plugin/application. It should normal matching to your main package in the project.