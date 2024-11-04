The **`MarkerTrackingSettings`** is a data structure to store [**`MarkerTrackingSystem`**](Marker-Tracking-System) settings.

> [!WARNING]
> You also must have a ***skinName*-MarkerTracking-settings.xml** file in 
> the root of each content skin directory that requires marker tracking. 
> See [File Structure](File-Structure) for more details about the FAST 
> file structure.

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Udp Connection Id | The name of the [**`UdpConnection`**](Udp-Connection) with marker tracking data. | | X |
| Max Num Markers | The maximum number of markers that this marker tracking system can track. This value can be found in the Computer Vision app. | | X |

## Access the marker tracking settings

> [!WARNING]
> To use **`MarkerTrackingSettings`** and **`MarkerTrackingSettingsLoader`** you must declare an instance of marker tracking settings in your activity settings using the `[XmlIgnore]` attribute.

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

``` csharp
ActivitySettings activitySettings = FAST.Application.settings;
MarkerTrackingSettings markerTrackingSettings = activitySettings.markerTrackingSettings;
```

## Example XML file

This is an example of the **`MarkerTrackingSettings`** in the **Geology-MarkerTracking-settings.xml** 
file from the **FAST Object Investigation** template.

> [!NOTE]
> The `maxNumMarkers` property is called `MaximumNumberOfMarkers` in the XML file.

``` xml
<?xml version="1.0"?>
<MarkerTrackingSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <UdpConnectionId>Computer Vision</UdpConnectionId>
    <MaximumNumberOfMarkers>24</MaximumNumberOfMarkers>
</MarkerTrackingSettings>
```

## See also

* [MarkerTrackingSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_tracking_settings.html)