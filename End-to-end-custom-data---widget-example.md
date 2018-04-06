Note: import statements are omitted from all these examples for brevity's sake

For this example, we will define a custom data type for encoding 2D coordinates (X and Y), and a widget for displaying this data.

# Defining a custom data type

```java
package com.example.data;

public final class Point2D extends ComplexData<Point2D> {

  private final double x;
  private final double y;

  public Point2D(double x, double y) {
    this.x = x;
    this.y = y;
  }

  public double getX() {
    return x;
  }

  public double getY() {
    return y;
  }

  @Override
  public Map<String, Object> asMap() {
    return Maps.<String, Object>builder()
      .put("x", x)
      .put("y", y)
      .build();
  }

  public Point2D withX(double x) {
    return new Point2D(x, this.y);
  }

  public Point2D withY(double y) {
    return new Point2D(this.x, y);
  }

  // equals, hashcode, toString, etc. omitted for brevity

}
```

```java
package com.example.data;

public final class Point2DType extends ComplexDataType<Point2D> {

  public static final Point2DType Instance = new Point2DType();
  
  private Point2DType() {
    super("Point2D", Point2D.class);
  }

  @Override
  public Function<Map<String, Object>, Point2D> fromMap() {
    return map -> new Point2D(
        Maps.getOrDefault(map, "x", 0.0),
        Maps.getOrDefault(map, "y", 0.0)
    );
  }

  @Override
  public Point2D getDefaultValue() {
    return new Point2D(0, 0);
  }
}
```

# Defining an FXML widget

## Simple widget

A simple widget whose view is defined by FXML. This widget simply shows the X and Y coordinates of a point in two separate text areas; a more complex widget could, for example, display the point on a coordinate system.

```java
package com.example.widget;

@Description(name = "Point2D", dataTypes = Point2D.class)
@ParamatrizedController("Point2DWidget.fxml")
public final class Point2DWidget extends SimpleAnnotatedWidget<Point2D> {

  @FXML
  private Pane root;
  @FXML
  private Label xLabel;
  @FXML
  private Label yLabel;

  @FXML
  private void initialize() {
    // dataOrDefault is a field in SimpleAnnotatedWidget that's a EasyBind object
    // containing either the data source's value or the default value for
    // this widget's data type, if no source is present
    // In this case, it holds a Point2D object
    xLabel.textProperty().bind(
      dataOrDefault
        .map(Point2D::getX)
        .map(Number::toString));
    yLabel.textProperty().bind(
      dataOrDefault
        .map(Point2D::getY)
        .map(Number::toString));
  }

  @Override
  public Pane getView() {
    return root;
  }
}
```

```xml
<!-- com/example/widget/Point2DWidget.fxml -->
<VBox xmlns="http://javafx.com/javafx" xmlns:fx="http://javafx.com/fxml"
      fx:controller="com.example.widget.Point2DWidget"
      fx:id="root"
      minWidth="64" minHeight="48"
      spacing="4">
  <Label fx:id="xLabel" text="0.0"/>
  <Label fx:id="yLabel" text="0.0/>
</VBox>
```

# Exporting from a plugin

```java
package com.example;

@Description(group = "com.example", name = "Example Plugin", version = "0.0.0", summary = "An example plugin")
public class ExamplePlugin extends Plugin {

  // Gets the data types defined by this plugin
  @Override
  public List<DataType> getDataTypes() {
    return ImmutableList.of(
      Point2DType.Instance
    );
  }

  // Gets the components defined by this plugin
  @Override
  public List<ComponentType> getComponents() {
    return ImmutableList.of(
      WidgetType.forAnnotatedWidget(Point2DWidget.class)
    );
  }

  // Gets the default components to use for each data type
  @Override
  public Map<DataType, ComponentType> getDefaultComponents() {
    return ImmutableMap.<DataType, ComponentType>builder()
      .put(Point2DType.Instance, WidgetType.forAnnotatedWidget(Point2DWidget.class))
      .build();
  }

}
```