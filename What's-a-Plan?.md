To simplify the parsing process, the **Plan** annotation is currently used as a catch-all to decorate all methods that are to modify other functions. This is subject to change, and this page (hopefully) will be updated to reflect that.

The **Plan** annotation has two parameters:
* `method`: the *case-sensitive* name of the method to modify, or `<init>` for the constructor
* `type`: the `PlanType` of either `INJECT_BEFORE`, `INJECT_AFTER`, or `OVERWRITE`.

**Note**: The decorated method must have the exact same signature (modifiers, return type, and parameters) as the targeted method, otherwise an `PlanSignatureException` will be thrown. This is to prevent various runtime errors that may be generated if, for instance, you try to access a shadowed instance variable from an instance method that is injected into a static method. The **only exception** to this is when the ctor of a class is targeted, in which case the decorated method must be `private` and `void`.

A simple example is as follows:
```java
package blueprint;

public class Foo {
    public Foo() {
        System.out.println("Hello, foo!");
    }
}

...

@Blueprint(target = "blueprint.Foo")
public class FooInjector {
    public static void main(String[] args) {
        Blueprints.add(FooInjector.class);

        Foo foo = new Foo();
        // Outputs 'Hello, foo injection!'
    }

    @Plan(method = "<init>", type = PlanType.OVERWRITE)
    public void Foo() {
        System.out.println("Hello, foo injection!");
    }
}
```