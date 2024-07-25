The easiest way to manually configure the startup process is by using 
the **Startup Prefab** found in your Unity project under 
**Packages/FAST SDK/Runtime/Startup**. Drag and drop it into your 
scene at the root to use it.

> [!TIP]
> Alternatively, use the **FAST Startup** scene included in the SDK found 
in your Unity project under **Packages/FAST SDK/Assets/Scenes**. Drag 
and drop it into your project's **Assets** folder to copy it. The 
content of the **Startup Prefab** is already included and unpacked in 
this scene.

![Screenshot of Startup Prefab asset in Hierarchy](images/Startup-Prefab-Hierarchy.png)

## Components
| Component | Configuration |
| :--- | :--- |
| Application | Mouse cursor set to hide in a build but the Editor. |
| Key Binding | Default key presses for quit, show/hide mouse cursor, and fullscreen/windowed toggle.|
| Startup Manager | Updates the progress bar during startup and shows a white screen when the Activity scene is loaded.|
| Startup Loaders | Loads installation, settings, displays, assets, web request, serial connection, and UDP connection dependencies. |
| Loading Screen Manager and Loading Progress | Displays a loading progress bar. |
| White Screen Manager | Shows a white screen when the Activity scene is loaded. |