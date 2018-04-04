# Overview

Shuffleboard plugins are able to add custom widgets, data types, sources, and themes to enhance the operation of the
dashboard. The application has been designed to be totally dependent on plugins to provide sources and data; as a result,
the application isn't tied to any specific usecase - even FRC!

The shuffleboard application comes bundled with the following plugins:

- [Base plugin](plugins/Base-plugin.md) for FRC data types and widgets
- [NetworkTables plugin](plugins/NetworkTables-plugin.md) for data sources backed by NetworkTables
- [CameraServer plugin](plugins/CameraServer-plugin.md) for viewing and controlling MJPEG streams from WPILib's CameraServer

---

Plugins can provide any of the following:

- Custom dashboard components (widgets or layouts)
- Custom data sources
- Custom themes/stylesheets
- Custom data types
- Data serializers for recording and playback

As well as have the following properties:

- Name
- Group ID
- Version
- Description
- Dependencies
- Arbitrary plugin-specific properties

### Name

The name of the plugin should be short and descriptive

### Group ID

The ID of the group that develops the plugin. This should be unique per group to avoid conflicts; we recommend using
the reverse-DNS naming scheme that Java uses for its packages; for example, shuffleboards built-in plugins use
`edu.wpi.first.shuffleboard`.

### Version

A version string following [semantic versioning guidelines](http://semver.org).

### Description

This should be a fairly detailed description or overview of what the plugin provides.

### Dependencies

Plugins can depend on other plugins; for example, a plugin that requires network tables should depend on that plugin, or
a source that has custom widgets for FRC data types should depend on the base plugin.

### Arbitrary properties

Configurable plugins can provide custom properties that users can modify in the preferences dialog.

# Creating a custom plugin 

### Overview

Plugins are defined by subclassing `edu.wpi.first.shuffleboard.api.Plugin`:

```java
class Plugin {
  void onLoad();
  void onUnload();
  List<DataType> getDataTypes();
  List<SourceType> getSourceTypes();
  List<ComponentType> getComponents();
  Map<DataType, ComponentType> getDefaultComponents();
  List<TypeAdapter> getTypeAdapters();
  List<Theme> getThemes();
  List<Property<?>> getProperties();
}
```

[See the documentation for details on what these methods do](http://first.wpi.edu/FRC/roborio/release/docs/shuffleboard/api/edu/wpi/first/shuffleboard/api/plugin/Plugin.html)


Subclasses must be _top-level_ (not an inner class), _public_, and have a public _no-argument constructor_ (also known as a _default constructor_)
in order to be loaded. Note that a constructor can be omitted entirely, and often should be, since most plugin setup code should be in `onLoad`. Plugin classes _must_ also have a `@Description` annotation to tell the plugin loader its name, group, version, and a summary of what the plugin provides.

For example, this is a properly defined subclass:

```java
@Description(group = "com.example", name = "Good Plugin", version = "1.2.3", summary = "A good plugin")
public class GoodPlugin extends Plugin {

}
```

And this is not:

```java
@Description(group = "com.example", name = "Bad Plugin", version = "1.2.3", summary = "A bad plugin")
public class BadPlugin extends Plugin {

  // Bad! The only constructor takes an argument
  public BadPlugin(String foo) {
  }

}
```

Note: A plugin may have multiple constructors, _as long as there is a public no-argument constructor_.

### Dependencies

Shuffleboard plugins _must_ depend on the shuffleboard API library. Builds are located on
[the FRC maven server](http://first.wpi.edu/FRC/roborio/maven/release); plugin developers should use Maven or Gradle
(or any other build system with Maven artifact support)

Maven:
```xml
<dependency>
  <group>edu.wpi.first.shuffleboard</group>
  <name>api</name>
  <version>...</version>
</dependency>
```

Gradle:
```groovy
dependencies {
  implementation(group: "edu.wpi.first.shuffleboard", name: "api", version: ...)
}
```

Gradle (kotlin)
```kotlin
dependencies {
    implementation(group = "edu.wpi.first.shuffleboard", name = "api", version = ...)
}
```

Plugins can also depend on other arbitrary plugins. These should also be declared in the same way in the build file, as
well as be specified in the plugin class itself. 


#### Defining a dependency on another plugin

_**WARNING**: Plugins **must not** refer to classes defined in other plugins in fields or constructors_. If the plugin
defining those classes has not been loaded, those classes will not be available and the plugin will fail to be loaded.  
This does not apply to plugins bundled in the same JAR, since all classes will be loaded before attempting to load any
plugins.

As well as defining the dependency in the build system, the plugin class must also define it so that it is ensured to
never be loaded when its dependencies are not. This is done with the [`@Requires`](https://github.com/wpilibsuite/shuffleboard/blob/master/api/src/main/java/edu/wpi/first/shuffleboard/api/plugin/Requires.java) annotation.

`@Requires` defines a group ID, plugin name, and minimum required version. This annotation can be used multiple times to define multiple dependencies:

```java
@Requires(group = "com.example", name = "Good Plugin", minVersion = "1.2.3")
@Requires(group = "edu.wpi.first.shuffleboard", "Base", minVersion = "1.0.0")
@Description(group = "com.example", name = "MyPlugin", version = "1.2.3", summary = "An example plugin")
public class MyPlugin extends Plugin {

}
```

Note that versions _must_ follow semantic versioning and do not support wildcards like `+`. The versions are also the
_minimum_ or _oldest_ version allowed; all versions of the plugin since _at least_ that version are considered to fulfil
the requirements. For example, depending on version `1.0.0` of a plugin will allow it to be loaded if version `1.0.1` of
the dependency is loaded, but not version `0.9.9`.

# Adding custom plugins to shuffleboard

Shuffleboard will automatically load all plugin JARs located in `~/Shuffleboard/plugins` at startup. Plugin JARs not located in this directory can be loaded manually with the "Load plugin" button on the plugin manager window, and will be cached and loaded when shuffleboard starts up in the future. The cache can be cleared with the "Clear cache" button.

