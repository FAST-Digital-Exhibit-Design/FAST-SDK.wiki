The `LoadingScreenManager` component manages the GUI for the startup loading screen progress and errors.

Since the `LoadingScreenManager` component is part of the **FAST Startup** scene 
and the **Startup Prefab**, you shouldn't need to manually add this component. 
Just be sure to verify that you have a **Loading Canvas** for each display that 
should show startup loading progress.

![Screenshot of LoadingScreenManager component in Inspector](images/Startup-LoadingScreenManager-Inspector.png)

## Properties

| Property | Description |
| --- | --- |
| Loading Progresses | The list of progress bars to update during startup loading, which is automatically filled at runtime. |


## Adding a canvas

If you need to add a canvas, select the **Loading Canvas (1)** and duplicate it. 
Then adjust the **Target Display** property on the **Canvas** component.

![Screenshot of LoadingScreenManager component in Hierarchy](images/Startup-LoadingScreenManager-Hierarchy.png)

## See also

* [LoadingScreenManager class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_loading_screen_manager.html)