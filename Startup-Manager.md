The **`StartupManager`** component implements startup and loader management. 
It runs through a list of [**`StartupLoaders`**](Startup-Loader) to load and initialize resources 
on startup. UnityEvents are triggered after each load for a progress update and 
a final event is triggered when all [**`StartupLoaders`**](Startup-Loader) have loaded.

Since the **`StartupManager`** component is part of the **FAST Startup** scene 
and the **Startup Prefab**, you shouldn't need to manually add this component. 
Just be sure to verify that the properties are configured as desired. If you 
don't want to show the white screen after startup, remove it from the **Success Event**. 
On the other hand, if you want to trigger another callback on the **Loading Event** or 
**Success Event**, add it.

> [!WARNING]
> If you find yourself trying to use the **`StartupManager`** in code, you may be doing something wrong. Make sure you have reviewed and understand the structure of the [**Startup Prefab**](Startup-Prefab) and the functionality of the **`StartupManager`** and [**`StartupLoader`**](Startup-Loader).

![Screenshot of StartupManager component in Inspector](images/StartupManager-Inspector.png)

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Loading Event | Calls the function(s) subscribed to this `UnityEvent` when a [**`StartupLoader`**](Startup-Loader) is done loading. This is preconfigured to update the loading progress bar. | | |
| Success Event | Calls the function(s) subscribed to this `UnityEvent` when all [**`StartupLoaders`**](Startup-Loader) are done loading. This is preconfigured to turn off the loading screen and turn on a a white screen saver (to help reduce display burn-in).| | |
| Startup Loaders | The list of [**`StartupLoaders`**](Startup-Loader) to load. You don't need to assign this list because it is automatically populated with active child [**`StartupLoaders`**](Startup-Loader) at runtime. | X | |

## See also

* [StartupManager class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_startup_manager.html)