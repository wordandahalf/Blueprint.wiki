**NOTE**: This tutorial explains how Blueprint *should* work, not how it works currently. Please wait for the next commit before expecting any of this to work.

For this series of tutorials, we will be working with these two example classes:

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

// When executed, this code will output:
// > Hello, foo!
// > Hello, bar!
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

That's all the setup you need! Next, we head into the world of injection with Blueprint!
### The Inject annotation
The `Inject` annotation is the simplest of the various injection annotations. It has the parameters `target` and `at`.
* `target`: The *case-sensitive* name of the method to inject into.
* `at`: The `At` annotation which describes the location within the target method to inject into.

The `At` annotation has two parameters as well:
* `location`: The *case-insensitive* location in the method which to inject into. For this tutorial, we will be injecting at the first line of the method, which is indicated by using `"HEAD"` for this parameter.
* `args`: Any needed arguments for the `location` used. The simple locations need not any arguments, so this may be omitted.

For more information on the `At` annotation, please [see the wiki article on it.](https://github.com/wordandahalf/Blueprint/wiki/Documentation:-At)

For this tutorial, let's inject a `Sysout` into the `Foo#getFoo()` method. To do this, we need to add a new method into the `FooInjector` class. Here are the rules for methods decorated with a `Inject` annotation:
1. It must be a private and void method
2. If the target method is an instance method, then the decorated method must also be an instance method.
   Likewise, if the target method is static, then the decorated method must also be static.
3. It must have the same parameters as the target method

Note: if rules 2 and 3 are broken, Blueprint will try to work around that, but it may run into errors, if, for example, you tried to access a shadowed instance field from a method that should have been static.

With these rules in mind, lets add a new method into our `FooInjector` class:
```java
package blueprintTest;

@Blueprint(target = "blueprintTest.Foo")
public class FooInjectior {

...

    @Inject(target = "getFoo", at = @At(location = "HEAD"))
    private void getFoo() {
        System.out.println("Hello, from injection!");
    }
}
```

With this method added, if you were to run this code now, you would get the following output:
```
> Hello, from injection!
> Hello, foo!
> Hello, bar!
```

Congratulations! You now can use basic injection using Blueprint! There are several other tutorials to continue with, the next of which should be Tutorial #2