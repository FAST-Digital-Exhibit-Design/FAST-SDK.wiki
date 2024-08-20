The **`MarkerToggle`** component is a predefined tool for a 2-state toggle. 
The toggle is a physical switch with 2 states, `A` and `B`. A marker is placed 
in each state, such that only 1 mark is visible and tracked at a time. 
Use the **Marker Toggle Prefab** to instantiate this tool with default 
attributes and assignments.

![Screenshot of MarkerToggle component in Inspector](images/MarkerToggle-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [MarkerTool](Marker-Tool)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Value | Identifies the state of the toggle that is currently being tracked. | | |
| Option A | The identifier to use for when state `A` is being tracked. | | |
| Option B | The identifier to use for when state `B` is being tracked. | | |
| Option A Marker | The tracking data for the marker used by state `A`.| | |
| Option B Marker | The tracking data for the marker used by state `B`. | | |
| Option A Point Image | UI `Image` to visualize the position of the marker used by state `A`. | | |
| Option A Id Text| UI `TMP_Text` to label the ID of the marker used by state `A`. | | |
| Option A Value Text | UI `TMP_Text` to label the value of state `A`. | | |
| Option B Point Image | UI `Image` to visualize the position of the marker used by state `B`. | | |
| Option B Id Text| UI `TMP_Text` to label the ID of the marker used by state `B`. | | |
| Option B Value Text | UI `TMP_Text` to label the value of state `B`. | | |


## Marker Button Prefab

![Screenshot of MarkerTogglePrefab component in Hierarchy](images/MarkerTogglePrefab-Hierarchy.png)

You can add a pre-configured **`MarkerToggle`** component using the 
**Marker Toggle Prefab** found in your Unity project under 
**Packages/FAST SDK/Runtime/Marker Tracking/Marker Tools**. Drag and drop 
it into your scene hierarchy.

> [!IMPORTANT]
> When using the **Marker Toggle Prefab**, you still need to assign 
> the **`MarkerTool.trackingSystem`** property.

| Game Object | Description |
| :--- | :--- |
| Marker Toggle Prefab | An instance of the **`MarkerToggle`** component. |
| Option A Point | An `Image` to visualize the position of the marker used by state `A`. |
| Option A ID | A `TMP_Text` to label the ID of the marker used by state `A`. |
| Value (Option A) | A `TMP_Text` to label the value of state `A`. |
| Toggle Label (Option A) | A `TMP_Text` to label the tool in state `A`. |
| Option B Point | An `Image` to visualize the position of the marker used by state `B`. |
| Option B ID | A `TMP_Text` to label the ID of the marker used by state `B`. |
| Value (Option B) | A `TMP_Text` to label the value of state `B`. |
| Toggle Label (Option A) | A `TMP_Text` to label the tool in state `B`. |

## See also

* [MarkerToggle class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_toggle.html)