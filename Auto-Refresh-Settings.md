The **`AutoRefreshSettings`** is a component that automatically refreshes 
the activity settings on an interval and triggers a `UnityEvent` on every 
refresh. Using this component is a good alternative if you don't want to 
use the **Alignment Tool**, but still want a way to edit the XML settings 
file and refresh the settings while the activity is running.

> [!TIP]
> Connect this component to a key press that toggles it enabled/disabled, 
so the settings aren't constantly being refreshed unnecessarily.

![Screenshot of AutoRefreshSettings component in Inspector](images/AutoRefreshSettings-Inspector.png)

## Properties

| Property | Description |
| :--- | :--- |
| Is Auto Refresh | Set to `true` to automatically refresh the activity settings. |
| On Refresh Settings | Calls the function(s) subscribed to this `UnityEvent` when the activity settings are refreshed. |
| Refresh Rate Seconds | The refresh rate in seconds. |

## Access updated settings using **`OnRefreshSettings()`** event

To access settings when they are automatically refreshed, create a public 
function where you will access and use **`FAST.Application.settings`**. Make 
sure your function is a member of a component that is attached to an instanced 
`GameObject`.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Example_AutoRefreshSettings : MonoBehaviour
{
    public void OnAutoRefreshSettings()
    {
        ActivitySettings settings = FAST.Application.settings;
        
        // Do something with the settings that have been refreshed. 
        _ = settings.myCustomValue;
    }
}
```

Then assign the `GameObject` and the function as a callback on the 
**`OnRefreshSettings()`** event.

![Screenshot of OnRefreshSettings() event assigned in Inspector](images/AutoRefreshSettings-Example-OnRefreshSettings.png)

## See also

* [AutoRefreshSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_auto_refresh_settings.html)