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

### Loading mods

To use a mod that you have written you need to export your mod to a jar file. More than one mod class can be put into a single jar file. Place the jar file inside the mods folder *(If you do not have a mods folder, you can make it yourself)*. Running the game will check files in this directory and load them dynamically.