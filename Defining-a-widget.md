Widgets are a basic building block in shuffleboard. They allow users to view, modify, and interact with data. Shuffleboard's builtin plugins ([Base](base-plugin), [NetworkTables](networktables-plugin), and [CameraServer](cameraserver-plugin)) provide many widgets for the basic data types, as well as many of the FRC-specific data types. However, these widgets may not be enough, or a plugin defines a widget that uses a custom data type. In this case, a custom widget is required.

# The widget interface

`Widget` inherits from two other interfaces: `Component` and `Sourced`. `Component` is the most basic building block of components that be displayed in shuffleboard. `Sourced` is an interface for things that can handle and interface with data sources to display or modify data. `Widget` also defines a method for getting custom properties of the widget, which will be able to be modified by users; for example, a number slider's orientation or range could be custom properties to allow user customization.

Since there is so much to do to define a widget, there are several intermediate implementations in the API package to help define them. (See [Widget Types](widget-types) for details).

# Exporting from a plugin

Widgets are not automatically discovered when loading plugins; the defining plugin _must_ explicitly export it for it to be usable. This approach is taken to allow multiple plugins to be defined in the same JAR.

### For annotated widgets

For widgets whose classes are annotated with `@Description`

```java
@Description(...)
public class MyPlugin extends Plugin {

  @Override
  public List<ComponentType> getComponents() {
    return ImmutableList.of(
      WidgetType.forAnnotatedWidget(MyAnnotatedWidget.class)
    );
  }

}
```


### For non-annotated widgets


For widgets whose classes are _not_ annotated with `@Description`

```java
@Description(...)
public class MyPlugin extends Plugin {

  @Override
  public List<ComponentType> getComponents() {
    return ImmutableList.of(
      new AbstractWidgetType<MyWidget>("My Widget Name", new HashSet<>(/* supported data types */)) {
        @Override
        public MyWidget get() {
          return new MyWidget(); // or other initialization method needed to fully set up the widget
        }
      }
    );
  }

}
```

Suffice it to say, always use annotated widgets when possible. It's much simpler to use.

### Setting the default widget

If you want to use a widget as the default for a certain data type, that will need to be set from the plugin's `getDefaultComponents()` method. A widget set as the default still needs to be exported with `getComponents()`.

```java
public class MyPlugin extends Plugin {

  @Override
  public List<ComponentType> getComponents() {
    return ImmutableList.of(
      WidgetType.forAnnotatedWidget(MyAnnotatedWidget.class)
    );
  }

  @Override
  public Map<DataType, ComponentType> getDefaultComponents() {
    return ImmutableMap.<DataType, ComponentType>builder()
      .put(MyDataType.Instance, WidgetType.forAnnotatedWidget(MyAnnotatedWidget.class)
      .build();
  }
 
}
```