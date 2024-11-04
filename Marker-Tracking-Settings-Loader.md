The **`MarkerTrackingSettingsLoader`** component loads the [**`MarkerTrackingSettings`**](Marker-Tracking-Settings) from the current skin folder where this activity is installed on startup.

> [!WARNING]
> To use **`MarkerTrackingSettings`** and **`MarkerTrackingSettingsLoader`** you must declare an instance of marker tracking settings in your activity settings using the `[XmlIgnore]` attribute.

![Screenshot of MarkerTrackingSettingsLoader component in Inspector](images/MarkerTrackingSettingsLoader-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`StartupLoader`**](Startup-Loader)

## Declaring an instance of marker tracking settings

``` csharp
using FAST;
using System.Xml.Serialization;

public class ActivitySettings : BaseSettings
{
    // Add your custom settings here

    [XmlIgnore]
    public MarkerTrackingSettings markerTrackingSettings;
}
```

## See also

* [MarkerTrackingSettingsLoader class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_tracking_settings_loader.html)