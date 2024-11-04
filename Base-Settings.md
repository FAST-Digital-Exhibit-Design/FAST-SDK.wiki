The **`BaseSettings`** is a base class for activity settings which should 
be used to derive an activity settings class and add custom settings, if needed.

> [!WARNING]
> You must create an activity settings class that derives from **`BaseSettings`**. 
> You also must have a ***skinName*-settings.xml** file in the root of 
> each content skin directory. See [File Structure](File-Structure) for 
> more details about the FAST file structure.

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Activity Id | A unique name for the activity. Consider enumerating the name if there are multiple instances of the same activity. For example, `Activity1` or `Activity2`. | | X |
| Log Settings | The [**`LogSettings`**](Log-Settings) for the activity. | | X |
| Asset Settings | The [**`AssetSettings`**](Asset-Settings) for the activity. | | X |
| Display Settings | The [**`DisplaySettings`**](Display-Settings) for the activity. | | X |
| White Screen Settings | The [**`WhiteScreenSettings`**](White-Screen-Settings) for the activity. | | X |
| Web Request Settings | The list of [**`WebRequestSettings`**](Web-Request-Settings) for each [**`WebRequest`**](Web-Request) in the activity. | | X |
| Udp Connection Settings | The list of [**`UdpConnectionSettings`**](Udp-Connection-Settings) for each [**`UdpConnection`**](Udp-Connection) in the activity. | | X |
| Serial Connection Settings | The list of [**`SerialConnectionSettings`**](Serial-Connection-Settings) for each [**`SerialConnection`**](Serial-Connection) in the activity. | | X |
| Alignment Settings | The list of [**`AlignmentTransformSettings`**](Alignment-Transform-Settings) and [**`AlignmentRectTransformSettings`**](Alignment-Rect-Transform-Settings) for each [**`AlignmentTransform`**](Alignment-Transform) and [**`AlignmentRectTransform`**](Alignment-Rect-Transform) in the activity. | | X |

## Derive your activity settings class

> [!NOTE]
> The derived class in the example below is called `ActivitySettings`, but you 
can use whatever name you prefer.

``` csharp
using FAST;

public class ActivitySettings : BaseSettings
{
    // Add your custom settings here
}
```

> [!WARNING]
> To use **`MarkerTrackingSettings`** and **`MarkerTrackingSettingsLoader`** you must declare an instance of marker tracking settings in your activity settings using the `[XmlIgnore]` attribute.

``` csharp
[XmlIgnore]
public MarkerTrackingSettings markerTrackingSettings;
```

## Access the activity settings

``` csharp
// Access the settings as the derived class, like ActivitySettings (common)
ActivitySettings activitySettings = FAST.Application.settings;

// Or, access the settings as BaseSettings (uncommon)
BaseSettings baseSettings = FAST.Application.settings;
```

## Example XML file

This is an abbreviated example of the **Geology-settings.xml** file from the 
**FAST Object Investigation** template.

``` xml
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <activityId>ObjectInvestigationTable</activityId>
  <logSettings>
    <isLogging>true</isLogging>
    <numberOfLogs>10</numberOfLogs>
  </logSettings>
  <assetSettings>
    <languages>
      <string>EN</string>
      <string>ES</string>
    </languages>
    <prefixFileName>#Skin-#Language-</prefixFileName>
    <suffixFileName />
    <prefixErrorMessage />
    <replacementErrorMessage />
    <suffixErrorMessage />
  </assetSettings>
  <displaySettings>
    <numberOfDisplays>1</numberOfDisplays>
    <prefixErrorMessage />
    <replacementErrorMessage />
    <suffixErrorMessage />
  </displaySettings>
  <whiteScreenSettings>
    <onScreenMessage />
    <durationMinutes>0</durationMinutes>
    <isTouchInput>false</isTouchInput>
    <isMouseInput>false</isMouseInput>
    <isAxisInput>false</isAxisInput>
    <isKeypressInput>false</isKeypressInput>
    <isSerialInput>false</isSerialInput>
    <serialInputCount>10</serialInputCount>
    <isUdpInput>false</isUdpInput>
    <udpInputCount>1</udpInputCount>
  </whiteScreenSettings>
  <udpConnectionSettings id="Computer Vision">
    <localReceivePort>60000</localReceivePort>
    <localSendPort>60001</localSendPort>
    <remoteIpAddress>127.0.0.1</remoteIpAddress>
    <remotePort>50000</remotePort>
    <prefixErrorMessage />
    <replacementErrorMessage />
    <suffixErrorMessage />
  </udpConnectionSettings>
  <alignmentSettings>
    <AlignmentRectTransformSettings name="Scanner-Progress.png">
      <position x="0" y="0" z="0" />
      <rotation z="0" />
      <scale xyz="0" />
      <size x="0" y="0" />
    </AlignmentRectTransformSettings>
    <AlignmentRectTransformSettings name="Tray-Spotlight.png">
      <position x="0" y="0" z="0" />
      <rotation z="0" />
      <scale xyz="0" />
      <size x="0" y="0" />
    </AlignmentRectTransformSettings>
    <AlignmentRectTransformSettings name="Scanner-Spotlight.png">
      <position x="0" y="0" z="0" />
      <rotation z="0" />
      <scale xyz="0" />
      <size x="0" y="0" />
    </AlignmentRectTransformSettings>
  </alignmentSettings>
</ActivitySettings>
```

## See also

* [BaseSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_base_settings.html)