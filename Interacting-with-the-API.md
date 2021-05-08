Manipulating crafting filters is very simple. Here are some examples:

### [Get NCP instance](https://github.com/VerduzcoTristan/NoCraftPlus/blob/bf59ecc5cd305e29fe4f98504b99bb85700e5d96/src/main/java/net/corruptmc/nocraftplus/NoCraftPlugin.java#L183)
```java
NoCraftPlugin ncp = NoCraftPlugin.getNoCraftPlusPlugin();
```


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

### [Check if all crafting is disabled](https://github.com/VerduzcoTristan/NoCraftPlus/blob/bf59ecc5cd305e29fe4f98504b99bb85700e5d96/src/main/java/net/corruptmc/nocraftplus/NoCraftPlugin.java#L177)
```java
ncp.isAllDisabled()
```
Lots more to come!