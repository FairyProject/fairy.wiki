# Commands

The command module represents the Fairy module allowing users to interact directly with services, repositories and any sort of handler via the logistic of commands. This feature is predominantly used in bots (Discord, Slack, Telegram, etc...), in shell applications (trading automations etc...) and in Game servers (Minecraft, Rust, etc..).

By default, you must extend the `BaseCommand`, as seen below

```java
@Obj
@Command(value = "testfairy", permissionNode = "fairy.test")
@CommandPresence(DefaultPresenceProvider.class)
public class TestCommand extends BaseCommand {

    @Override
    public void onHelp(CommandContext sctx) {
        sctx.sendMessage(MessageType.INFO, "Halo!");
    }

}
```

First, lets deconstruct our annotations:
- `@Obj`: Typical annotation which will you find pretty much everywhere. This allows for the 
Fairy framework to inject your command
- `@Command`: This is what determines the typical info about your command, such as the name etc...
- `@CommandPresence`: Completely optional if you're going to make use of the CommandContext message
feature. This provides an interface which will link Fairy to whichever platform you're using.

