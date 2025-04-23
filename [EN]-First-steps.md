# Welcome to Godot Simple Config

The first step to using the plugin is understanding how the **GameConfig** autoload works. It can be found at  
```res://addons/godot-simple-config/GameConfig/GameConfig.tscn```

## GameConfig, ConfigManager, and AbstractConfig

![image](https://github.com/user-attachments/assets/fab1ae6d-b702-411f-827c-f85adbaaeb39)

GameConfig is a node that manages the process of saving, loading, and accessing your project's settings. It accesses the configurations with the help of several "ConfigManager" nodes, which you can see in the image above. Likewise, each "ConfigManager" also has several nodes of the "AbstractConfig" type.

![image](https://github.com/user-attachments/assets/a150b6b4-834a-4359-a74d-15a62e51576d)

Each "AbstractConfig" can be used to represent any configuration, and once it's placed into a "ConfigManager", it's ready for use. Several configurations are already set up and ready to use with minimal effort. For anything the plugin doesn't provide, you can simply extend the "AbstractConfig" class, create your custom behavior, and then add it to the "ConfigManager".

> If none of the existing categories meet your needs, you can also create your own category within the settings—just add a new "ConfigManager", and everything will work out of the box.

## Setting Up Your Options Scene

As mentioned earlier, most of the plugin configuration works from the get-go. The idea is to offer a ready-to-use structure from the beginning. Now, the important part is understanding how to integrate it into your game.

Some components are already available—not just complete option screens but also **Control**-type fields that sync with the plugin's default configurations. But to start off, let’s build an options interface from scratch, starting with the first node. I'll point out any ready-made components as we go along.

### Creating the Interface

We'll first create a UI scene. The setup is shown in the image below. The basic structure includes a **TabContainer** to hold multiple tabs, with each tab representing a configuration group. Each configuration is organized into fields inside a **GridContainer**. Finally, at the bottom, we have buttons to apply the settings.

![SceneTree1](https://github.com/user-attachments/assets/65f417a0-cf12-465b-a60a-398dd4eca77b)  
![Palco1](https://github.com/user-attachments/assets/c2563b85-0c84-4621-9855-61422bc35b38)

Let’s begin by creating the VSYNC field. Make sure your **GridContainer** has the **Columns** parameter set to two. Then add a **Label**, followed by a **Checkbox**.

> Godot provides more VSYNC options beyond just on/off, but for this example, we'll keep it simple.

![Column](https://github.com/user-attachments/assets/2b421498-490a-4be9-a9f3-aad42e625f65)  
![Palco2](https://github.com/user-attachments/assets/49245e39-0185-4b18-bc45-4a90857d43d1)  
![SceneTree2](https://github.com/user-attachments/assets/605a5524-6e7a-4901-8960-ee4ba4bd27e0)

We'll add a script to our Vsync field, so every time it's toggled, the Vsync setting gets updated in the settings center. The simplest way to do this is to override the **_toggled** method with the code below:

```gdscript
func _toggled(toggled_on: bool) -> void:
	var new_vsync_value : int = DisplayServer.VSYNC_ENABLED \
	 if toggled_on \
	 else DisplayServer.VSYNC_DISABLED
	
	GameConfig.set_config("Video", "VSync", new_vsync_value, true)
```

This part is straightforward: you use the new **Checkbox** value to decide whether to enable or disable Vsync.

```gdscript
	var new_vsync_value : int = DisplayServer.VSYNC_ENABLED \
	 if toggled_on \
	 else DisplayServer.VSYNC_DISABLED
```

Now let’s explain the function call at the end, since it's a function from the plugin:

- `GameConfig`: This is the Autoload we mentioned earlier.
- `set_config`: This function is responsible for assigning a new value to one of our configurations.

The parameters of this function are:

- The "Manager" to which we want to send the instruction;
- The specific configuration we want to change;
- The new value we want to assign.

This gives us a node that configures the game’s Vsync setting in a simple and intuitive way.

But now, what if we want to **sync the value** of the **Checkbox**? That’s important, because every time the game starts, the scene needs to initialize with the current value. Luckily, we have a group of nodes that handle this task, all part of the "FieldSync" family.

## Field Sync

**FieldSync** nodes help us connect to **GameConfig** and synchronize any configuration changes. To make it work, all we need to do is:

- Add the node as a child of the **Checkbox** (or whatever node you want to update)
- Set in the Inspector which property to sync and how.
- Done! The settings will now be synced.

We have three options for how to perform the synchronization.

## FieldSyncProperty

This syncs a property of the parent node. Just specify the **ConfigManager**, the name of the configuration, and which parent property to sync.

![image](https://github.com/user-attachments/assets/04db9bcf-af25-489f-aad9-e6ef47d8cda9)

This node should only be used when synchronization is direct and requires no conversion. Otherwise, the next nodes are needed.

## FieldSyncCallable

Synchronization happens via a function call on the parent node. See the **WindowResolution** node, which uses this feature since its sync process requires conversion.

![image](https://github.com/user-attachments/assets/b2c1581f-2a78-4b2e-b63c-4ee185d9dcc6)

## FieldSyncSignal

A signal is emitted every time a property from **GameConfig** is updated.

![image](https://github.com/user-attachments/assets/2196e927-9291-4410-8a3b-091e0867c302)

## Conclusion

With this, you've learned 80% of what’s necessary to use the plugin. Of course, there are more advanced features you'll need to explore to fully utilize the plugin, but this tutorial is just a starting point.

If you have any questions, feel free to open issues on this repository.
