# Overview

The NetworkTables plugin provides data sources backed by ntcore. Since the `LiveWindow` and `SmartDashboard` classes
in WPILib use NetworkTables to send the data to the driver station, this plugin will need to be loaded in order to use
those classes.

# NetworkTable sources

There are two kinds of data sources for information in NetworkTables: one for single entries, and one for whole tables, called single-key and composite sources, respectively. These sources determine their type when they are created; single-key sources look at the type of the value of the entry, and composite sources look for a `.type` entry in the subtable, then does a lookup to find a registered data type with that name.

## Composite sources

### Table layout

For a complex data type to be usable from NetworkTables, the table must have a `.type` entry with a String value that _exactly_ matches the name of the data type in shuffleboard. The output of the data object's `asMap` method will be mapped to entries in the table.

For example, a 2D point data type:

```java
class Point2DType extends ComplexDataType<Point2D> {

  // "Point2D" is the string the NetworkTable source
  // will look for in the .type entry
  static String TYPE_NAME = "Point2D";

  Point2DType() {
    super(TYPE_NAME, Point2D.class);
  }
  // ...
}

class Point2D extends ComplexData<Point2D> {

  private final double x, y;

  // Constructor, getters, etc. omitted for brevity

  @Override
  public Map<String, Object> asMap() {
    return Maps.<String, Object>builder()
        .put("x", x) // Will be entry "x" in the table
        .put("y", y) // Will be entry "y" in the table
        .build();
  }
}
```

Would look something like this in a NetworkTable:

```
/table
  .type="Point2D" // EXACTLY the same string specified in the Point2DType constructor
  x=2.72
  y=3.14
```