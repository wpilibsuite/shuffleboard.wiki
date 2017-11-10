Defining custom data has three steps: 

1. Create an _immutable_ class that contains the data
2. Create a subclass of `DataType`
3. Export them in the defining plugin

## Creating a data class

Data classes are a standard OO structure that are simple containers that have no logic. In Java, they can also be called
`POJOs` (**P**lain **O**ld **J**ava **O**bjects). In shuffleboard, these classes should be _immutable_ to prevent changing
the data objects, since data sources are only triggered when the data object (_not_ the contents of that data) are changed.

Data classes should also override the default `equals` and `hashcode` methods to make sure that different objects with
equivalent fields are considered equivalent themselves.

Complex data (ie anything that has more than one field) should subclass `ComplexData`. 

### Examples

#### Simple data

This is a simple data class that has a single field. Since type erasure means that there is no `List<Foo>` class, it needs
to be wrapped in a data class:

```java
public final class MyListData {

  private final ImmutableList<Foo> foos;

  public MyListData(Collection<Foo> foos) {
     // An immutable copy is used to prevent changes.
     // Any call to add(), remove(), etc. will throw an exception
    this.foos = ImmutableList.copyOf(foos);
  }

  public ImmutableList<Foo> getFoos() {
    return foos;
  }

  public MyListData addFoo(Foo newFoo) {
    List<Foo> newList = new ArrayList<>(this.foos);
    newList.add(newFoo);
    return new MyListDatas(newList);
  }

  public MyListData removeFoo(Foo toRemove) {
    if (this.foos.contains(toRemove)) {
      List<Foo> newList = new ArrayList<>(this.foos);
      newList.remove(toRemove);
      return new MyListData(newList);
    } else {
      // There wouldn't be a change, so there's no point in creating a new data object
      return this;
    }
  }

  // equals, hashcode omitted for brevity

}
```

Note that the `addFoo` and `removeFoo` methods return new data objects instead of modifying the existing object. This is
a key principle of immutable data.

#### Complex data

```java
public final class Point extends ComplexData<Point> {

  private final double x;
  private final double y;

  public Point(double x, double y) {
    this.x = x;
    this.y = y;
  }

  @Override
  public Map<String, Object> asMap() {
    Map<String, Object> map = new HashMap<>();
    map.put("x", this.x);
    map.put("y", this.y);
    return map;

    // could also be:
    // return Maps.<String, Object>builder()
    //    .put("x", this.x)
    //    .put("y", this.y)
    //    .build();
  }

  public double getX() {
    return x;
  }

  public double getY() {
    return y;
  }

  public Point withX(double newX) {
    return new Point(newX, this.y);
  }

  public Point withY(double newY) {
    return new Point(this.x, newY);
  }

  // equals, hashcode omitted for brevity

}
```

Again, note that instead of a `setX` or `setY` this class has `withX` and `withY` methods that create new `Point` objects
instead of manipulating the existing object.

Complex data also has a `asMap()` function that lets the data be represented as a simple map

## Creating a data type

#### Simple data type

```java
public final class MyDataType extends SimpleDataType<MyData> {

  private static final String NAME = "MyData";

  public MyDataType() {
    super(NAME, MyData.class);
  }

  @Override
  public MyData getDefaultValue() {
    return new MyData(/* reasonable default parameters */);
  }

}
```

#### Complex data type

```java
public final class PointDataType extends ComplexDataType<Point> {

  private static final String NAME = "Point";

  public PointDataType() {
    super(NAME, Point.class);
  }

  @Override
  public Function<Map<String, Object>, Point> fromMap() {
    return map -> {
      return new Point((double) map.getOrDefault("x", 0.0), (double) map.getOrDefault("y", 0.0));
    };
    // A constructor could also be added to the Point class that takes a map, letting us do simply:
    // return Point::new;
  }

  @Override
  public Point getDefaultValue() {
    // use default values of 0 for X and Y coordinate
    return new Point(0, 0);
  }

}
```

## Putting it all together

Creating these classes doesn't do much if shuffleboard isn't aware of them. The data type will have to be exported by
the plugin in the `getDataTypes()` method:

```java
public class MyPlugin extends Plugin {

  @Override
  public List<DataType> getDataTypes() {
    return ImmutableList.of(new MyDataType());
  }

}
``` 

And that's all!

If you create a widget that supports this data type, you'll have to set it in its `getDataTypes()` method,
or with a `@Description` annotation on the widget class like:

```java
@Description(name = "MyWidget", dataTypes = {MyDataType.class})
public class MyWidget extends AnnotatedWidget {
  // ...
}
```

or  

```java
@Description(name = "MyWidget", dataTypes = {MyData.class})
public class MyWidget extends AnnotatedWidget {
  // ...
}
```  


For the annotation, using either the class of the data type (`MyDataType.class`) or the data's class itself
(`MyData.class`) will work. It's personal preference on which to use. However, the widget _must_ subclass
`AnnotatedWidget` in order to get the automatic implementations of `getName()` and `getDataTypes()`.
