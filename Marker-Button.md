The **`MarkerButton`** component is a predefined tool for a button. This 
is a physical button with 2 states, `up` and `pressed down`. One marker 
is placed on the button housing as reference for the button position and 
must always be visible. A second marker is placed on a mechanism that 
moves down when the button is pressed and up when released. The second 
marker is only visible in the up state and occluded in the down state. 
Use the **Marker Button Prefab** to instantiate this tool with default 
attributes and assignments.

![Screenshot of MarkerButton component in Inspector](images/MarkerButton-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [MarkerTool](Marker-Tool)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Value | Identifies the state of the button as either `up` and `pressed down`. | | |
| Button Reference Marker | The tracking data for the reference marker. | | |
| Button Press Marker | The tracking data for the button press marker. | | |
| Button Reference Point Image | UI `Image` to visualize the position of the reference marker. | | |
| Button Reference Id Text| UI `TMP_Text` to label the ID of the reference marker. | | |
| Button Press Image | UI `Image` to visualize the position of the button press marker. | | |
| Button Press Id Text | UI `TMP_Text` to label the ID of the button press marker. | | |
| Button Value Text | UI `TMP_Text` to label the **`MarkerButton.value`**. | | |

## Marker Button Prefab

![Screenshot of MarkerButtonPrefab component in Hierarchy](images/MarkerButtonPrefab-Hierarchy.png)

You can add a pre-configured **`MarkerButton`** component with 1 marker 
using the **Marker Button Prefab** found in your Unity project under 
**Packages/FAST SDK/Runtime/Marker Tracking/Marker Tools**. Drag and drop 
it into your scene hierarchy.

> [!IMPORTANT]
> When using the **Marker Button Prefab**, you still need to assign 
> the **`MarkerTool.trackingSystem`** property.

| Game Object | Description |
| :--- | :--- |
| Marker Button Prefab | An instance of the **`MarkerButton`** component. |
| Button Reference Point | An `Image` to visualize the reference marker position. |
| Button Reference ID | A `TMP_Text` to label the reference marker ID. |
| Button Reference Label | A `TMP_Text` to label the type of tool. |
| Value | A `TMP_Text` to label the **`MarkerButton.value`**. |
| Button Press Point | An `Image` to visualize the button press marker position. |
| Button Press ID | A `TMP_Text` to label the button press marker ID. |

## See also

* [MarkerButton class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_button.html)