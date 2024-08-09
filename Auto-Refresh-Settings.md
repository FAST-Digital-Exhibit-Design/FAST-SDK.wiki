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

## See also

* [AutoRefreshSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_auto_refresh_settings.html)