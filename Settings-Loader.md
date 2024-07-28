The `SettingsLoader` component loads the activity configuration and settings 
XML files on startup.

If the configuration file doesn't exist, it will be written to the `Application.activityDirectory`. 
And if the settings file doesn't exist, it will be written to the `Application.assetsDirectory`.

![Screenshot of SettingsLoader component in Inspector](images/SettingsLoader-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [Startup Loader](Startup-Loader)

| Property | Description |
| :--- | :--- |
| Settings Script | The script (as an asset) that derives from `BaseSettings` to define the settings for this activity. |

The following properties are automatically filled in at runtime:

| Property | Description |
| :--- | :--- |
| Config Settings | The configuration settings loaded at runtime. The skin is specified here and used to load the correct activity settings. |
| └ Skin | The name of the skin to load. |

> [!CAUTION]
> * You must assign the **Settings Script** with your own activity settings script that derives from `BaseSettings`.

### How to create a Settings Script

1. In Unity, create a new **C# Script** and give it a name that makes sense to you. 
For example, you could call it **ActivitySettings.cs**.

2. Edit the **ActivitySettings.cs** script to the following:

    ``` csharp
    using System.Collections;
    using System.Collections.Generic;
    using UnityEngine;
    using FAST;

    public class ActivitySettings : BaseSettings
    {
        // Add custom settings here 
    }
    ```

3. If you have custom settings they can be added to this class definition.

## See also

* [SettingsLoader class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_settings_loader.html)