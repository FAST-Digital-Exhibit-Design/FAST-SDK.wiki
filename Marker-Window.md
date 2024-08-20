The **`MarkerWindow`** component is a predefined tool for a "magic" window. 
This is a physical, rectangualr window that you can project onto and reveal 
a different layer of content within it. A marker it place in each corner 
of the window as a reference for the projection area. All 4 marker must 
always be visible. Use the **Marker Window Prefab** to instantiate this 
tool with default attributes and assignments.

![Screenshot of MarkerWindow component in Inspector](images/MarkerWindow-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [MarkerTool](Marker-Tool)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Value | Identifies this window. | | |
| Window Markers | The tracking data for the markers used by this window.. | | |
| Window Point Images | UI `Image` to visualize the position of markers used by this window. | | |
| Window Id Texts| UI `TMP_Text` to label the IDs of the markers used by this window. | | |
| Window Value Text | UI `TMP_Text` to label the **`MarkerWindow.value`**. | | |
| Window Mesh Filter | The quad `MeshFilter` to visualize the projection area of this window. | | |

## Marker Window Prefab

![Screenshot of MarkerWindowPrefab component in Hierarchy](images/MarkerWindowPrefab-Hierarchy.png)

You can add a pre-configured **`MarkerWindow`** component with 1 marker 
using the **Marker Window Prefab** found in your Unity project under 
**Packages/FAST SDK/Runtime/Marker Tracking/Marker Tools**. Drag and drop 
it into your scene hierarchy.

> [!IMPORTANT]
> When using the **Marker Window Prefab**, you still need to assign 
> the **`MarkerTool.trackingSystem`** property.

| Game Object | Description |
| :--- | :--- |
| Marker Window Prefab | An instance of the **`MarkerWindow`** component. |
| Window Point Top-Left | An `Image` to visualize the top-left marker position. |
| Window ID Top-Left | A `TMP_Text` to label the top-left marker ID. |
| Window Point Top-Right | An `Image` to visualize the top-right marker position. |
| Window ID Top-Right | A `TMP_Text` to label the top-right marker ID. |
| Window Point Bottom-Right | An `Image` to visualize the bottom-right marker position. |
| Window ID Bottom-Right | A `TMP_Text` to label the bottom-right marker ID. |
| Window Point Bottom-Left | An `Image` to visualize the bottom-left marker position. |
| Window ID Bottom-Left | A `TMP_Text` to label the bottom-left marker ID. |
| Value | A `TMP_Text` to label the **`MarkerWindow.value`**. |
| Window Label | A `TMP_Text` to label the type of tool. |
| Window Mesh | A quad `MeshFilter` to visualize the projection area of this window. |

## See also

* [MarkerWindow class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_window.html)