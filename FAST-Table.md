If you're building a FAST interactive table experience, you may want to follow 
the infrastructure conventions and Unity project settings that we used for all 
the FAST Exemplars. The SDK is flexible, so you can deviate from our design but 
it may be helpful to understand how and why we used our setup so you can avoid 
common alignment issues.

## Infrastructure Areas

![Diagram showing the projector, table, controls, and camera area dimensions measured in feet and pixels](images/TableExample-Dimensions.png)

| Infrastructure Area | Physical Dimensions | Pixel Dimensions | Pixel Density| Aspect Ratio |
| :--- | :--- | :--- | :--- | :--- |
| Projector View | 6.4 ft x 4 ft | 1920 x 1200 | 25 PPI | 16:10 |
| Table | 5 ft x 3 ft | 1500 x 900 | 25 PPI | 5:3 |
| Table + Controls | 6 ft x 4 ft | 1800 x 1200 | 25 PPI | 3:2 |
| Camera View (remapped) | 5 ft x 3.33 ft | 1500 x 1000 | 25 PPI | 3:2 |
| Camera View (native) | 5 ft x 3.33 ft | 3072 x 2048 | 51.2 PPI | 3:2 |

### Where do these dimensions come from?

We designed a standardized table to be large enough for multiple people 
to use and approachable from all sides, but still small enough to be accessible 
for a range of reaching abilities. We also wanted to have modular attachments 
for graphic panels, trays to hold objects or tools, and physical input controls 
(buttons, sliders, dials, etc.). We settled on a 5 ft x 3 ft table with a 6 in 
area around all sides for the modular attachments.

We determined the projector hardware based on cost, expected availability, 
and overlapping exhibit project needs. Due to the aspect ratios, we aligned the 
projection area to the table + controls area so that the height is filled.

For the camera, we looked for one with the highest resolution and fastest 
framerate at a reasonable price. We deciced we would maximize the camera 
resolution by only tracking objects inside the table area, not the controls area 
or beyond. Again, the aspect ratio is why we aligned the camera area to the 
table area so that the width is filled.

All areas are aligned based on their center points because we want to support 
interactive designs where the table can be used from all sides.

## Unity Setup

> [!NOTE]
> If you haven't reviewed the [Hello World Example](Hello-World-Example), now 
would be a good time to do that and make sure you understand the general setup 
of the SDK in Unity.

### Before you begin

* Setup a Unity project using the FAST SDK with at least a Startup scene.
* These steps will assume you have completed the [Hello World Example](Hello-World-Example).

### 1. Create an Activity scene using the Table scene in the SDK:

* Use a scene template to create the Table scene by navigating to 
Unity's main menu and selecting **File > New Scene**.

* In the New Scene dialog window select **FAST Table Scene Template**, 
then select the **Create** button.

* Save the scene by navaigating Unity's main menu and selecting 
**File > Save As**. Name it however you want.

  ![Screenshot of New Scene creation screen in Unity](images/TableExample-CreateScene.png)

  **OR**

* Manually copy an example FAST Table scene by navigating to Unity's 
**Project** window and opening the following path **Packages > FAST SDK > Assets > Scenes**.

* Select the **FAST Table** scene, then drag and drop it to your 
project's **Assets** folder to copy it.

* Right-click on your copy of the Table scene to rename it however you want.

  ![Screenshot of FAST Table scene screen in Project window](images/TableExample-CopyScene.png)

### 2. Assign the scene loading order:

* Navigate to Unity's main menu and select **FAST > Change Startup Scene (Scene 0) or Activity Scene (Scene 1)...** 
to open the **Build Settings** window.

* Verify that your Startup and FAST Table scenes are listed in the 
**Build Settings** window under **Scenes In Build**. If not, drag 
and drop either missing scene to add it.

* Within the **Scenes In Build** section, drag and drop the scenes 
to reorder them so the Startup scene is index `0` and the FAST Table scene 
is index `1`.

* If you have an Activity scene from the [Hello World Example](Hello-World-Example), 
you can uncheck it to disable it or remove it from the list.

* Close the **Build Settings** window when you are finished.

  ![Screenshot of the Scenes In Build in the Build Settings window](images/TableExample-AssignScenes.png)

### 3. Customizing the Table scene

#### Game Window

* Set your **Game Window** resolution to 1920 x 1200 pixels.
    
* If that resolution doesn't exist, use the **+** (plus-sign) in the the 
    resolution dropdown menu to create a new **Fixed Resolution** at 1920 x 1200 pixels.

#### Main Camera

* By default, the camera is set to an **Orthographic** projection sized to match 
    the projector resolution of 1920 x 1200 pixels (the size is 1/2 the height, 600).
    
* An **Orthographic** projection works well for 2D graphics, but if you're 
    using 3D graphics then it should be changed to a **Perspective** projection.

#### Activity Key Binding

* By default, the **G** key is set toggle guide lines showing the dimensions of 
the projector view, table area, controls area, and camera view. Reassign or delete 
this key binding as needed.

#### Audio Narration 

* By default, the [Audio Player](Audio-Player) is confiugured for stereo, 
2-channel, output. Adjust this as needed.

* We usually recommend that all activities have meaningful broadcast audio for 
accessibility, but if you aren't providing that or you want to use a different 
audio playback system then you can delete this GameObject.

#### Table

* Contains a Canvas with guide lines for the dimensions of the projector view, 
table area, controls area, and camera view.

* This can be used as the primary Canvas, but it's not required. If you're using 
2D graphics you can add them here as children in the hierarchy.

#### Marker Tracking System

* This is added for convenience, but if you aren't using marker tracking with 
the [FAST Computer Vision](https://github.com/FAST-Digital-Exhibit-Design/FAST-Computer-Vision) system then you can delete this GameObject.

* See [Marker Tracking System](Marker-Tracking-System) for usage documentation

#### Alignment Tool

* Many times when using a projector you want specific graphics to align with 
physical landmarks, but it's difficult to get the correct alignment in just the 
Unity Editor. The [Alignment Tool](Alignment-Tool-Prefab) provides a GUI to help 
make alignment adjustments to specific GameObjects at runtime in situ.

* Add an [Alignment Tranform](Alignment-Transform) or [Alignment Rect Tranform](Alignment-Rect-Transform) to any GameObjects that you want to expose to the [Alignment Tool](Alignment-Tool-Prefab) for alignment adjustment.

* By default, the **A** key is set toggle the [Alignment Tool](Alignment-Tool-Prefab) window. Reassign this key binding as needed.
