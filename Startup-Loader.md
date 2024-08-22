The **`StartupLoader`** is a base class to help load resources or dependencies 
on startup. Each type of **`StartupLoader`** executes different loading steps 
depending on the resource or dependency, but every **`StartupLoader`** communicates 
updates and state to the [**`StartupManager`**](Startup-Manager) and the [**`LoadingScreenManager`**](Loading-Screen-Manager).

Derive from this class to create your own customized startup loaders for 
peripherals, settings,, or other dependencies that you want to verify or 
load on startup.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

public class CustomStartupLoader : StartupLoader
{
    // Add custom attributes

    override protected IEnumerator ExecuteLoad()
    {
        // Add custom loading functionality
    }
}
```

![Screenshot of StartupManager component in Inspector](images/StartupLoader-Inspector.png)

## Properties

> [!CAUTION]
> * If you don't assign the [**`LoadingScreenManager`**](Loading-Screen-Manager)**`.UpdateProgressMessage()`** and [**`LoadingScreenManager`**](Loading-Screen-Manager)**`.UpdateErrorMessage()`** callbacks to the **Loading Event** and **Error Event**, then loading progress and error messages won't be shown on the loading screen.
>
> * If you don't assign the [**`StartupManager`**](Startup-Manager)**`.DoneLoading()`** callback to the **Success Event**, then your **`StartupLoader`** will load but the entire startup process with stop and the activity won't be able to start.

| Property | Description |
| :--- | :--- |
| Loading Message Duration | The amount of time in seconds to show a loading progress message from this **`StartupLoader`**. |
| Loading Event | Calls the function(s) subscribed to this `UnityEvent` when there is a loading progress message. Add a callback to [**`LoadingScreenManager`**](Loading-Screen-Manager)**`.UpdateProgressMessage()`** to display this message on the loading screen.|
| Error Event | Calls the function(s) subscribed to this `UnityEvent` when there is an error message. Add a callback to [**`LoadingScreenManager`**](Loading-Screen-Manager)**`.UpdateErrorMessage()`** to display this error on the loading screen.|
| Success Event | Calls the function(s) subscribed to this `UnityEvent` when this **`StartupLoader`** is done loading. Add a callback to [**`StartupManager`**](Startup-Manager)**`.DoneLoading()`** to run the next **`StartupLoader`**.|

## See also

* [StartupLoader class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_startup_loader.html)