The **`LoadingProgress`** component implements the GUI for the startup loading 
screen progress and errors.

Since the **`LoadingProgress`** component is part of the **FAST Startup** scene 
and the **Startup Prefab**, you shouldn't need to manually add this component. 
Just be sure to verify that you have a **Loading Canvas** for each display that 
should show startup loading progress.

> [!WARNING]
> If you find yourself trying to use the **`LoadingProgress`** in code, you may be doing something wrong. Make sure you have reviewed and understand the structure of the [**Startup Prefab**](Startup-Prefab) and the functionality of the **`LoadingProgress`** and [**`LoadingScreenManager`**](Loading-Screen-Manager).

![Screenshot of LoadingProgress component in Inspector](images/LoadingProgress-Inspector.png)

## Properties

| Property | Description |
| :--- | :--- |
| Progress Group | The parent `GameObject` all progress GUI elements are grouped under. |
| Progress Title | The progress message title. |
| Progress Message | The progress message and any additional details. |
| Progress Bar Value | The progress bar percentage in the range `[0, 100]`. |
| Progress Bar Fill | The progress bar fill image. |
| Error Group | The parent `GameObject` all error GUI elements are grouped under. |
| Error Title | The error message title. |
| Error Message | The error message and any additional details. |


## Adding a canvas

If you need to add a `Canvas`, select the **Loading Canvas (1)** and duplicate it. 
Then adjust the **Target Display** property on the `Canvas` component.

![Screenshot of LoadingScreenManager component in Hierarchy](images/LoadingScreenManager-Hierarchy.png)

## See also

* [LoadingProgress class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_loading_progress.html)