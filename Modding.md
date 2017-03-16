Modding in Last Try is pretty simple. Every mod is just a set of java classes, packed into a `.jar` file. 

### Setting up the environment

TODO

### Creating your mod

Once the environment is set up you are ready to create your mod class. Create a class that extends `org.egordorichev.lasttry.mod.Mod` and implement the methods:

* `public void onLoad()`
* `public void onUnload()`

From the `onLoad()` method you can use the Mod API to add keybinds and access game data.

### Modding API

```java
public static Player getPlayer();
```

```java
public static World getWorld();
```

```java
public static Enemy createEnemy(int id);
```
	
```java
public static Enemy spawnEnemy(int id, int x, int y);
```

```java
public static void defineEnemy(int id, Class<? extends Enemy> enemyClass);
```

```java
public static void addKeyBinding(int key, Callable callable);
```

TODO: description