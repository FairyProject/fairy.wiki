## Register
@Register is an annotation that allows you to register an instance as [`SimpleContainerObject`](https://github.com/FairyProject/fairy/wiki/Container#simplecontainerobject) depend on the return value of the **annotated static method**

Annotation: `io.fairyproject.container.Register`

Example:
```java
import io.fairyproject.container.Register;
import org.bukkit.Bukkit;
import org.bukkit.Server;

public class ExampleClass {

    @Register
    public static Server registerServer() {
        return Bukkit.getServer();
    }
...
```

After having it registered you can directly lookup by ``Containers.get(Server.class)`` or using [`@Autowired field injection`](https://github.com/FairyProject/fairy/wiki/Autowired)