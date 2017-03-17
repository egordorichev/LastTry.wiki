Modding in Last Try is pretty simple. Every mod is just a set of java classes, packed into a `.jar` file. 

### Setting up the environment

Download and compile Last Try:

```bash
git clone https://github.com/egordorichev/LastTry.git
cd LastTry
Compile project

mvn package
cp ./targets/lasttry-1.0-SNAPSHOT.jar ./
```

TODO: generate maven file

### Creating your mod

Once the environment is set up you are ready to create your mod class. Create a class that extends `org.egordorichev.lasttry.mod.Mod` and implement the methods:

* `public void onLoad()`
* `public void onUnload()`

From the `onLoad()` method you can use the Mod API to add keybinds and access game data.

### Modding API

```java
public static Player getPlayer();
```

Returns reference to client's player. 

```java
public static World getWorld();
```

Returns reference to client's world. 

```java
public static Enemy createEnemy(int id);
```

Returns new enemy, created with id, or **null** if it is not found.
	
```java
public static Enemy spawnEnemy(int id, int x, int y);
```

Spawns a new enemy with given id in the world at given position. Returns reference to it.

```java
public static void defineEnemy(int id, Class<? extends Enemy> enemyClass);
```

Defines enemy with given id. After calling this method, you can create and spawn your enemies like all other.

```java
public static void addKeyBinding(int key, Callable callable);
```

Adds key listener, that calls given callable, when key with given id is pressed. As id use Slick2d `Input` defined keys.

### Loading mods

To use a mod that you have written you need to export your mod to a jar file. More than one mod class can be put into a single jar file. Place the jar file inside the mods folder *(If you do not have a mods folder, you can make it yourself)*. Running the game will check files in this directory and load them dynamically.