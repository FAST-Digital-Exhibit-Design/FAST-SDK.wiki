This example provides step-by-step instructions to configure the FAST SDK 
startup process.

## Before You Begin

* Create a new Unity project with a default scene
* Follow the [Installation](installation) instructions to add the FAST SDK 
and its dependencies to your project

![Screenshot of New Project creation screen in Unity Hub](images/HelloWorldExample-NewProject.png)

## Procedure

### 1. Create the Activity scene:

* If you used a Unity project template, a default scene should have 
been created. Use this as your Activity scene and rename it however 
you want.

### 2. Create the Startup scene:

* Use a scene template to create the Sartup scene by navigating to 
Unity's main menu and selecting **File > New Scene**.

* In the New Scene dialog window select **FAST Startup Scene Template**, 
then select the **Create** button.

* Save the scene by navaigating Unity's main menu and selecting 
**File > Save As**. Name it however you want.

  ![Screenshot of New Scene creation screen in Unity](images/HelloWorldExample-CreateScene.png)

  **OR**

* Manually copy an example Startup scene by navigating to Unity's 
**Project** window and opening the following path **Packages > FAST SDK > Assets > Scenes**.

* Select the **FAST Startup** scene, then drag and drop it to your 
project's **Assets** folder to copy it.

* Right-click on your copy of the Startup scene to rename it however you want.

  ![Screenshot of FAST Startup scene screen in Project window](images/HelloWorldExample-CopyScene.png)

### 3. Assign scene loading order:

* Navigate to Unity's main menu and select **FAST > Change Startup Scene (Scene 0) or Activity Scene (Scene 1)...** to open the **Build Settings** window.

* Verify that your Startup and Activity scenes are listed in the 
**Build Settings** window under **Scenes In Build**. If not, drag 
and drop either missing scene to add it.

* Within the **Scenes In Build** section, drag and drop the scenes 
to reorder them so the Startup scene is index `0` and the Activity scene 
is index `1`.

* Close the **Build Settings** window when you are finished.

  ![Screenshot of the Scenes In Build in the Build Settings window](images/HelloWorldExample-AssignScenes.png)

### 4. Auto-load the Startup when entering Editor play mode:

* Navigate to Unity's main menu and select **FAST > Auto-Load Startup Scene on Play (Scene 0)** 
to automatically load the Start scene regardless of which scene you 
have open when you enter Play mode. This gurantess that the Editor 
will load the Startup scene, then the Activity scene just like a 
compiled build.

### 5. Create the FAST file structure:

* Navigate to Unity's **Project** window, right-click on the 
**Assets** folder, and select **Show in Explorer** to open an 
Explorer window of your Unity project.

  ![Screenshot of Unity project file structure](images/HelloWorldExample-CreateFileStructure-1.png)

* In the root, add a new folder called `Build`.

* Within the **Build** folder create folders for `Application`, 
`Assets`, and `Logs`.

  ![Screenshot of Build folder file structure](images/HelloWorldExample-CreateFileStructure-2.png)

* Also within the **Build** folder create a `config.xml` file and 
fill it in as follows:

``` XML
<?xml version="1.0"?>
<ConfigSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <skin>HelloWorld</skin>
</ConfigSettings>
```
> [!NOTE]
> We're using "HelloWorld" as the skin name, but you can use whatever 
name you want as long as you are consistent.

* Navigate to the **Build/Assets** folder and create a new folder 
for the skin assets called `HelloWorld`.

* Within the **HelloWorld** folder create a folder for English assets 
called `EN` and a folder for non-language assets called `Shared`, 
which is a special folder name for assets that will be loaded for 
all languages.

  ![Screenshot of Build folder file structure](images/HelloWorldExample-CreateFileStructure-3.png)

* Also within the **HelloWorld** folder create a `HelloWorld-settings.xml` 
file and fill it in as follows:

``` XML
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <activityId>HelloWorld</activityId>
  <logSettings>
    <isLogging>true</isLogging>
    <numberOfLogs>10</numberOfLogs>
  </logSettings>
  <assetSettings>
    <languages>
      <string>EN</string>
    </languages>
    <prefixFileName />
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
  <alignmentSettings />
</ActivitySettings>
```

### 6. Create the ActivitySettings.cs script:

* In Unity, create a new **C# Script** called `ActivitySettings.cs`.

* Edit the **ActivitySettings.cs** script to the following:

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

public class ActivitySettings : BaseSettings
{

}
```
The class is empty for this example, but properties can be added to 
this class definition to load/save custom settings.

### 7. Configure Startup scene Game Object properties:

* Open the Startup scene and navigate to the **Hierarchy** window.

* Unfold each Game Object along the path of **Startup > StartupManager > Load on Startup**.

* Select the **InstallationLoader (Required)** Game Object.

* In the **Inspector** window, look for the **Editor Install Directory** 
property on the **Installation Loader** Component and verify that it says 
`Build` to match the root folder name of our FAST file structure. If not, 
you can type it in.

    ![Screenshot of InstallationLoader in Hierarchy and Inspector](images/HelloWorldExample-ConfigureInstallationLoader.png)

> [!TIP]
> You can right-click on the property name to choose **Select Directory as Relative Path** 
or **Select Directory as Absolute Path** to open a File Explorer window 
that lets you select a folder to use.

* Select the **SettingsLoader (Required)** Game Object.

* From the **Project** window, drag and drop the **ActivitiySettings.cs** script 
into the **Settings Script** property on the **Activity Settings** Component 
in the **Inspector** window.

  ![Screenshot of SettingsLoader in Hierarchy and Inspector](images/HelloWorldExample-ConfigureSettingsLoader.png)

* Ignore the **DisplayLoader (Required)** and  **AssetsLoader (Required)** 
Game Objects for now. Their default properties should be correct.

* Select the **WebRequestLoader**, **SerialConnectionLoader**, and **UdpConnectionLoader** 
Game Objects and set them inactive. We won't be using them in this example. 
(You could also delete them if you want.)

* Select the **StartupManager** Game Object, which is at the path **Startup > StartupManager**.

* In the **Inspector** window, look for the **Success Event ()** on the **Startup Manager** Component.

* If you don't need to show a white screen on startup to reduce burn-in, 
remove the **WhiteScreenManager** element from the list. Also, delete any 
elements in the list that are **None (Object)** (empty).

### 8. Configure basic Player settings:

* Navigate to Unity's main menu and select **Edit > Project Settings...** 
to open the **Project Settings** window.

* Select **Player** from the menu on the left to open the **Player** settings.

* Change the **Company Name** and **Product Name** to what you would like 
them to be.

### 9. Testing in Play mode:

* Navigate to the top of the Unity window to select the Play button and 
enter Play mode.

* The Startup scene should load, go through the startup process, and then 
the Activity scene should load.

* You will see **Console** messages as the startup process happens, but 
there should be no warnings or errors.

### 10. Testing a build:

* Navigate to Unity's main menu and select **File > Build Settings...** 
to open the **Build Settings** window.

* Confirm your **Platform** settings and then select **Build**.

* In the File Explorer window that opens, select the **Build/Application** folder.

> [!WARNING]
> **Don't** select **Build and Run** because it will start the executable 
in the root of the Unity project instead of the **Build/Application** folder. 
Doing so will cause all the startup paths to be incorrect and the application won't run.

* When the build is finished, a File Explorer window to the **Application** 
folder should open. Double-click on the executable to run it and confirm 
the build works correctly.

  ![Screenshot of executable in the Build/Application folder](images/HelloWorldExample-TestBuild.png)