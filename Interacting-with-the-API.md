Manipulating crafting filters is very simple. Here are some examples:

### [Get NCP instance](https://github.com/VerduzcoTristan/NoCraftPlus/blob/bf59ecc5cd305e29fe4f98504b99bb85700e5d96/src/main/java/net/corruptmc/nocraftplus/NoCraftPlugin.java#L183)
```java
NoCraftPlugin ncp = NoCraftPlugin.getNoCraftPlusPlugin();
```

_You can also use the bukkit api to get the NCP instance_


### [Get a list of all current filters](https://github.com/VerduzcoTristan/NoCraftPlus/blob/bf59ecc5cd305e29fe4f98504b99bb85700e5d96/src/main/java/net/corruptmc/nocraftplus/NoCraftPlugin.java#L152)
```java
ncp.getFilters();

```

### [Add a filter](https://github.com/VerduzcoTristan/NoCraftPlus/blob/bf59ecc5cd305e29fe4f98504b99bb85700e5d96/src/main/java/net/corruptmc/nocraftplus/NoCraftPlugin.java#L157)
```java
ncp.addFilter(String material)
```

### [Remove a filter](https://github.com/VerduzcoTristan/NoCraftPlus/blob/bf59ecc5cd305e29fe4f98504b99bb85700e5d96/src/main/java/net/corruptmc/nocraftplus/NoCraftPlugin.java#L167)
```java
ncp.addRemove(String material)
```

### [Check if an item is disabled](https://github.com/VerduzcoTristan/NoCraftPlus/blob/ca2cd64a22cc5d71ac2e2932ec3d8e8b18d4725f/src/main/java/net/corruptmc/nocraftplus/NoCraftPlugin.java#L185)
```java
ncp.isBlocked(Material material)
```
Lots more to come!