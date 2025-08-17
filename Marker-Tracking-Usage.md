## Unity Setup

### 1. Configure Marker Tracking Settings

#### Add or enable a UDP connection loader in the Startup scene

![Screenshot showing the UDP Connection in the Hierarchy and Inspector](images/MarkerTrackingUsage-EnableUdpConnection.png)

The Computer Vision application communicates using UDP network messages so a 
[UDP Connection](UDP-Connection) is required to receive the marker tracking data.

* If you followed along with the [Hello World Example](Hello-World-Example), then you 
will already have a [UDP Connection](UDP-Connection) and [UDP Connection Loader](UDP-Connection-Loader).

* If not, you'll need to add a Game Object with both components attached as a 
child of the **Load On Startup** Game Object in the Hierarchy. 

* [UDP Connection Loader](UDP-Connection-Loader) assign the **Loading Event**, 
**Error Event**, and **Success Event** to the corresponding 
**LoadingScreenManager.UpdateProgressMessage**, **LoadingScreenManager.UpdateErrorMessage**, and **StartupManager.DoneLoading** callbacks.

* On the [UDP Connection](UDP-Connection), set the **Id** to a name that makes 
sense to you and set the **Local Receive Port** to match the part used by the 
Computer Vision application. The default port is `60000`.

* Since data only needs to be received from the Computer Vision application the 
values from **Local Send Port**, **Remote Ip Address**, and **Remote Port** don't 
matter.

#### Add a marker tracking settings loader to the Startup scene

![Screenshot showing the Marker Tracking Settings Loader in the Hierarchy and Inspector](images/MarkerTrackingUsage-AddMarkerTrackingSettingsLoader.png)

* Add a Game Object with [Marker Tracking Settings Loader](Marker-Tracking-Settings-Loader) attached as a child of the **Load On Startup** Game Object in the Hierarchy. 

* Assign the **Loading Event**, **Error Event**, and **Success Event** to the corresponding 
**LoadingScreenManager.UpdateProgressMessage**, **LoadingScreenManager.UpdateErrorMessage**, and **StartupManager.DoneLoading** callbacks.

#### Modify the Activity settings to include marker tracking settings

* Add a variable for a [Marker Tracking Settings](Marker-Tracking-Settings) reference to your Activity settings class.

  ``` csharp
  using FAST;
  using System.Xml.Serialization;

  public class ActivitySettings : BaseSettings
  {
      // Add your custom settings here

      // [XmlIgnore] is required because we are using a seperate XML file for marker tracking settings.
      [XmlIgnore]
      public MarkerTrackingSettings markerTrackingSettings;
  }
  ```

#### Add a Marker Tracking Settings XML file to your build directory

* Create a new XML file for your marker tracking settings named ***`YourSkinName`***`-MarkerTracking-settings.xml` in the ***`YourSkinName`*** folder of your build directory.

  ```
  YourActivityName (build directory)
  │   config.xml
  │   
  ├───Application
  │       YourActivityName.exe
  │                       
  ├───Assets
  │   └───YourSkinName
  │       │   YourSkinName-settings.xml
  │       │   YourSkinName-MarkerTracking-settings.xml <--- Add the XML file here
  │       │   
  │       ├───Language 1         
  │       ├───Language 2
  │       └───Shared
  │       
  └───Logs
  ```

* Fill in the XML file with the **Id** of the [UDP Connection](UDP-Connection) you are using for marker tracking. Also, specify the maximum number of markers that Computer Vision application is configured to track. The deafault is `24`.

* This is an example of the **`MarkerTrackingSettings`** in the **Geology-MarkerTracking-settings.xml** 
file from the **FAST Object Investigation** template.

  ``` xml
  <?xml version="1.0"?>
  <MarkerTrackingSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
      <UdpConnectionId>Computer Vision</UdpConnectionId>
      <MaximumNumberOfMarkers>24</MaximumNumberOfMarkers>
  </MarkerTrackingSettings>
  ```

## Connecting to the Computer Vision application