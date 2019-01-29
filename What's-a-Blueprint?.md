The **Blueprint** annotation is used to decorate *classes* to denote that it contains other injection-related annotations. 

Its only parameter, `target`, must be the *fully-qualified* name of the class to which all injection specified in the decorated class will be targeted at.

**Note:** Targeting JRE classes or classes that are already loaded is currently considered undefined behavior and will most likely not work.

Examples:

```java
@Blueprint(target = "io.github.wordandahalf.blueprint.Foo")
// Assuming it has yet to be loaded, you're all good!
@Blueprint(target = "io.github.wordandahalf.blueprint.annotations.Blueprint")
// Will most likely fail due to it already being loaded
@Blueprint(target = "java.lang.String")
// Will most likely fail due to it already being loaded and it being a system class
```