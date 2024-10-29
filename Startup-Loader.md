The **`StartupLoader`** is a base class to help load resources or dependencies 
on startup. Each type of **`StartupLoader`** executes different loading steps 
depending on the resource or dependency, but every **`StartupLoader`** communicates 
updates and state to the [**`StartupManager`**](Startup-Manager) and the [**`LoadingScreenManager`**](Loading-Screen-Manager).

> [!TIP]
> Derive from this class to create your own customized startup loaders for peripherals, settings, or other dependencies that you want to verify or load on startup.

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

## Access the number of **`StartupLoaders`** to execute on startup

``` csharp
// Print the number of StartupLoaders found and executed at startup
Debug.Log(FAST.StartupLoader.needToLoadCount);

// An example of the output this code produces:
/*
    5
*/
```

## Derive a custom **`StartupLoader`**

Most of the **`StartupLoader`** functionality is only needed when deriving a new, custom class. The following example shows how to access and use the functions and fields inherited from **`StartupLoader`** to implement a derived class.

> [!NOTE]
> The usage of **this** in the following example is meant to emphasize that the fields are inherited from **`StartupLoader`**. This extra context is redundant and not needed when writing your own code.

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
        // Set the loading title and message, then invoke the loading event
        // to intialize the UI with info about what your loader will do. 
        this.loadingTitle = "Verifying or loading a custom startup dependency. . .";
        this.loadingMessage = $"Something about the current state or step of the loader . . .";
        this.loadingEvent.Invoke(this.loadingTitle, this.loadingMessage);

        // Wait one frame so the UI can redraw to show the state
        yield return null;

        // Execute a step or some part of the loading process
        if (!ExecuteLoaderStep()) {
            // Set the error title and message, then invoke the error event
            // when an error occurs to provide info about what happened.
            this.errorTitle = "An error of some type occurred!";
            this.errorMessage = "Some details about the error and maybe a short suggestion.";
            this.errorEvent.Invoke(errorTitle, errorMessage);
            yield break;
        }

        // Wait for the either the loading message to be displayed long enough 
        // to be read. This value is adjustable on the Component in the Inspector.
        yield return new WaitForSecondsRealtime(this.loadingMessageDuration);

        // When all verification or loading steps are completed, invoke the
        // success event so the StartupManager moves on to executing the next 
        // StartupLoader.
        this.successEvent.Invoke();
    }
}
```

## Manually execute a **`StartupLoader`**

> [!NOTE]
> You generally should not need to manually call **`StartupLoader.Load()`** because the **`StartupLoaderManager`** automatically executes all child **`StartupLoaders`** on startup.

``` csharp
CustomStartupLoader customLoader = new();

// Manually execute a CustomStartupLoader, which derives from StartupLoader
customLoader.Load();
```

## See also

* [StartupLoader class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_startup_loader.html)