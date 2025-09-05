## Unity Setup

> [!NOTE]
> If you haven't reviewed the [FAST Table](FAST-Table) setup, now would be a good time 
to do that and make sure you understand the general setup of interactive table experiences.

### Before you begin

* Setup a Unity project using the FAST SDK with a Startup scene and Activity scene.
* These steps will assume you have completed the [FAST Table](FAST-Table) setup.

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

### 2. Configure Marker Tracking System

#### Add a Marker Tracking System Prefab to the Activity scene

* If you followed along with the [FAST Table](FAST-Table) setup, then you 
will already have a [Marker Tracking System](Marker-Tracking-System).

* If not, you can add a pre-configured **`MarkerTrackingSystem`** Game Object by 
navigating to Unity's **Project** window and copying the **Marker Tracking System Prefab** 
found in **Packages > FAST SDK > Assets > Scenes**. Drag and drop it into your 
Activity scene at the root to use it.

* Once added to your scene, you should unpack the prefab by right-clicking on it 
in the **Hierarchy** window and selecting **Prefab > Unpack Completely**.

#### Customizing the Marker Tracking System

* Select the child **Marker Canvas** GameObject and add a **Render Camera** to 
the Canvas component (usually this is the **Main Camera**). Or customize the 
**Render Mode** as desired.

* If you want the tracking area to be adjustable in the Activity settings, add 
an **`AlignmentRectTransform`** to the child **Tracking Area** GameObject.

## Connecting to the Computer Vision application