The **`LoadingScreenManager`** component manages the GUI for the startup loading 
screen progress and errors.

Since the **`LoadingScreenManager`** component is part of the **FAST Startup** scene 
and the **Startup Prefab**, you shouldn't need to manually add this component. 
Just be sure to verify that you have a **Loading Canvas** for each display that 
should show startup loading progress.

> [!WARNING]
> If you find yourself trying to use the **`LoadingScreenManager`** in code, you may be doing something wrong. Make sure you have reviewed and understand the structure of the [**Startup Prefab**](Startup-Prefab) and the functionality of the **`LoadingScreenManager`**, [**`LoadingProgress`**](Loading-Progress), and [**`StartupManager`**](Startup-Manager).

![Screenshot of LoadingScreenManager component in Inspector](images/LoadingScreenManager-Inspector.png)

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Loading Progresses | The list of progress bars to update during startup loading. | X | |


## Adding a canvas

If you need to add a `Canvas`, select the **Loading Canvas (1)** and duplicate it. 
Then adjust the **Target Display** property on the `Canvas` component.

![Screenshot of LoadingScreenManager component in Hierarchy](images/LoadingScreenManager-Hierarchy.png)

## See also

* [LoadingScreenManager class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_loading_screen_manager.html)