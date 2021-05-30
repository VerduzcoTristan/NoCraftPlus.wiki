There is only currently one event in the NCP API, that event is the [BlockedCraftingEvent](https://github.com/VerduzcoTristan/NoCraftPlus/blob/master/src/main/java/net/corruptmc/nocraftplus/events/BlockedCraftingEvent.java). This event contains the [PrepareItemCraftingEvent](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/event/inventory/PrepareItemCraftEvent.html) that was blocked. You can listen to this event just like any other Bukkit event. This event is cancellable.
```java
@EventHandler
public void onBlockedCraft(BlockedCraftingEvent event)
{
    PrepareItemCraftEvent craftEvent = event.getCraftEvent()
    //do stuff
}
```