Modding in Last Try is pretty simple. Every mod is just a set of java classes, packed into a `.jar` file. 

### Setting up the environment

TODO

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