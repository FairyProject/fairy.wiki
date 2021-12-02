Container is the Fairy instance storing system. It will handle **Lookup**, **Storing** and **Life Cycle** for container object.
It's inspired from Spring Framework's Bean system.

# ContainerObject
Every stored instance will be recognized ContainerObject in internal system. When an instance has ben stored into Container, it can be lookup by `Containers.get(Class)`.

> A ContainerObject should only have 1 single instance.

## BaseContainerObject
The base ContainerObject, It's the actual ContainerObject that life cycles are fully controlled by Fairy. Life cycle of container object has 5 states:

**Types inherited BaseContainerObject:**
- [`Service`](https://github.com/FairyProject/fairy/wiki/Service)
- [`Component`](https://github.com/FairyProject/fairy/wiki/Component)

| State | Description | Listen |
| ---------- | ---------- | ---------- |
| `CONSTRUCT` | The ContainerObject instance has just been constructed from conctructor. | Directly in constructor |
| `PRE_INIT` | The ContainerObject pre process in ContainerContext is done, but before any controller injection (Autowired fields injection, Subscriber injection etc) | `@PreInitialize` method |
| `POST_INIT` | After `PRE_INIT` and all controller injection is finished, finalizing initializes. This will be called while guaranteed other ContainerObject has been loaded. | `@PostInitialize` method |
| `PRE_DESTROY` | This ContainerObject are preparing to be destroyed, most likely when plugin/application is closing or manual disabling from `CotainerContext.disableObject()`. This will be called while guaranteed other ContainerObject hasn't been unloaded yet. | `@PreDestroy` method |
| `POST_DESTROY` | After `PRE_DESTROY` and this ContainerObject has been unloaded. | `@PostDestroy` method |

You can check current ContainerObject life cycle by `ContainerObject.isLifeCycle(LifeCycle)`.
Everything inherited from can listen to life cycle in BaseContainerObject by annotated method.

```java
import io.fairyproject.container.PostInitialize;
import io.fairyproject.container.PreInitialize;

...
    
    @PreInitialize // refer to PRE_INIT state
    public void onPreInitialize() {
        System.out.println("I have been pre initialized!");
    }

    @PostInitialize // refer to POST_INIT state
    public void onPostInitialize() {
        System.out.println("I have been post initialized!");
    }
```

Every ways/annotations to listen life cycle change are listed above in the states table.

## SimpleContainerObject
The simplified ContainerObject, it usually this ContainerObject are not fully controlled by Fairy Container Context. it's not constructed by Fairy, the content of instance is not predictable by Fairy. Plugins and `@Register` will register the instance as SimpleContainerObject.

> Life Cycle methods will not be taking care for SimpleContainerObject.