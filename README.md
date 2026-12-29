# 1.7 BigTree Memory Fix

A lightweight Legacy Fabric mod that fixes a memory leak in Minecraft 1.7.10 associated with large oak tree generation.

Originally developed for Minecraft speedrunning, where repeatedly generating new worlds across multiple instances can cause substantial memory usage over time.

## How it works

Minecraft's `BigTreeFeature` stores a reference to the world in which it is generating a tree. Because instances of this feature can persist across world resets, previously unloaded worlds can remain reachable and prevent garbage collection.

This mod injects a single line at the return of the tree generation method.

```java
this.world = null;
```

This releases the reference once generation has finished, allowing the garbage collector to reclaim memory associated with unloaded worlds.

The mod does not modify world generation logic, RNG, or gameplay mechanics.

## Building

Requires JDK 21 to build. The compiled mod targets Java 8.

```sh
./gradlew build
```

The compiled JAR will be located in `build/libs/`.

## License

Released under the [MIT License](LICENSE).