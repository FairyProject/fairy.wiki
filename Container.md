Container is the Fairy instance storing system. It will handle **Lookup**, **Storing** and **Life Cycle** for container object.
It's inspired from Spring Framework's Bean system.

# ContainerObject
Every stored instance will be recognized ContainerObject in internal system. When an instance has ben stored into Container, it can be lookup by `Containers.get(Class)`.

> A ContainerObject should only have 1 single instance.

## BaseContainerObject
The base ContainerObject, It's the actual ContainerObject that life cycles are fully controlled by Fairy. Life cycle of container object has 5 states:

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

## Service
Service is inherited from BaseContainerObject, it's a single instance ContainerObject that doesn't have a parent. For example, `PlayerManager` is a very common instance for Bukkit plugins, usually it purpose is to handle Player related stuff, and it's mostly single instance only. For the example, it fits very well for a Service structure.

To made a Service, it's simple. First create that class that you want to be Service, and add the annotation `@io.fairyproject.container.Service` on top of it, and you've successfully made a Service!
```java
package io.fairyproject.examplePlugin;

import io.fairyproject.container.Service;

@Service
public class ExampleService {

}
```

> On runtime, Fairy will scan through every classes in your main package *(which is what you set in gradle extension)*, so there is no need to reference the Service anywhere else in order to initialize it.

In further example, I want the service to store some data and having function to add/remove/read that datas:
```java
package io.fairyproject.examplePlugin;

import io.fairyproject.container.PostInitialize;
import io.fairyproject.container.Service;

import java.util.HashMap;
import java.util.Map;
import java.util.UUID;

@Service
public class ExampleService {
    private Map<UUID, String> dataByUuid;
    private UUID mainUuid;

    @PostInitialize
    public void onPostInitialize() {
        this.dataByUuid = new HashMap<>(); // You can do it directly on the field too, this is just an example.
        
        this.mainUuid = UUID.randomUUID();
        this.add(this.mainUuid, "helloWorld");
    }
    
    public UUID getMainUuid() {
        return this.mainUuid;
    }

    public void add(UUID uuid, String data) {
        this.dataByUuid.put(uuid, data);
    }

    public void remove(UUID uuid) {
        this.dataByUuid.remove(uuid);
    }
    
    public String get(UUID uuid) {
        return this.dataByUuid.get(uuid);
    }
}
```