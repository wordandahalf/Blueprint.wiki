In this series of tutorials, we will be working with these two example classes:

```java
package blueprintTest;

public class Foo {
    private String fooText = "";

    public Foo() {
        this.fooText = "Hello, foo!";
    }

    public String getFoo() { return this.fooText; }
    public void sayBar() { System.out.println("Hello, bar!"); }
}
```

and

```java
package blueprintTest;

public class FooInjectior {
    public static void main(String[] args) {
        Foo myFoo = new Foo();
        System.out.println(myFoo.getFoo());
        myFoo.sayBar();
    }
}
```

In this tutorial, you will learn the simplest of injection using Blueprint: injecting code into a method.
This is as simple as a few annotations and a method call.
### The Blueprint annotation
Firstly, the class that contains code you wish to inject must be decorated with a java
`Blueprint` annotation. It has one parameter, `target`, which should be set to the fully qualified name of the class which code should be injected into.

*A few caveats*: Blueprint currently does not support injecting into classes that have already been loaded, nor does it support injecting into JRE system classes.

The `Blueprint` annotation indicates to the `BlueprintAnnotationProcessor` that this class contains injection logic. However, in order for the annotation processor to scan the class, you must add it to the queue via `Blueprints#add`. The `add` method has three parameters, `clazz`, `loader`, and `classpath`.
* `Class<?> clazz`: The Class object which contains the injection logic, in this case `FooInjectior.class`
* `ClassLoader loader`: The ClassLoader which Blueprint will load the modified class with.
* `String classpath`: The classpath which Blueprint should look for the target class in.

For the sake of this tutorial and convention, we will use an overload of the `add` method that only needs the `clazz` parameter. This simply calls the other method with `loader` as `null` and `classpath` as `""`.

Using our examples, `FooInjectior` now looks like this:

```java
package blueprintTest;

@Blueprint(target = "blueprintTest.Foo")
public class FooInjectior {
    public static void main(String[] args) {
        Blueprints.add(FooInjectior.class);
...
```