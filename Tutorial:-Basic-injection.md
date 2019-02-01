Using Blueprint, injection is as simple as a few annotations and a method call.

Firstly, the class that contains code you wish to inject must be decorated with a ```Blueprint``` annotation. It has one parameter, target, which should be set to the fully qualified name of the class which code should be injected into.

A few caveats: Blueprint currently does not support injecting into classes that have already been loaded, nor does it support injecting into JRE system classes.

```java
@Blueprint(target = “”
```