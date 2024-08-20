The **`MarkerDial`** component is a predefined tool for dial control. This 
is a physical dial with a knob that rotates 360 degrees. One marker is 
placed on the dial housing as reference for the knob rotation. A second 
marker is placed on a gear connected to the knob and rotates as the knob 
rotates. The angle of rotation is measured in degrees as the difference 
between the orientation of the two markers. Both markers must always be 
visible. Use the **Marker Dial Prefab** to instantiate this tool with default 
attributes and assignments.

![Screenshot of MarkerDial component in Inspector](images/MarkerDial-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [MarkerTool](Marker-Tool)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Value | The dial rotation amount as a `string`. | | |
| Dial Reference Marker | The tracking data for the reference marker. | | |
| Dial Rotation Marker | The tracking data for the rotating knob marker. | | |
| Dial Reference Point Image | UI `Image` to visualize the position of the reference marker. | | |
| Dial Reference Id Text| UI `TMP_Text` to label the ID of the reference marker. | | |
| Dial Rotation Point Image | UI `Image` to visualize the position of the rotating knob marker. | | |
| Dial Rotation Id Text | UI `TMP_Text` to label the ID of the rotating knob marker. | | |
| Dial Value Text | UI `TMP_Text` to label the **`MarkerDial.value`**. | | |
| Angle | The dial rotation amount in the range of `[0, 360]` degrees. | | |

## Marker Dial Prefab

![Screenshot of MarkerDialPrefab component in Hierarchy](images/MarkerDialPrefab-Hierarchy.png)

You can add a pre-configured **`MarkerDial`** component with 1 marker 
using the **Marker Dial Prefab** found in your Unity project under 
**Packages/FAST SDK/Runtime/Marker Tracking/Marker Tools**. Drag and drop 
it into your scene hierarchy.

> [!IMPORTANT]
> When using the **Marker Dial Prefab**, you still need to assign 
> the **`MarkerTool.trackingSystem`** property.

| Game Object | Description |
| :--- | :--- |
| Marker Dial Prefab | An instance of the **`MarkerDial`** component. |
| Dial Reference Point | An `Image` to visualize the reference marker position. |
| Dial Reference ID | A `TMP_Text` to label the reference marker ID. |
| Dial Reference Label | A `TMP_Text` to label the type of tool. |
| Value | A `TMP_Text` to label the **`MarkerDial.value`**. |
| Dial Rotation Point | An `Image` to visualize the rotating knob marker position. |
| Dial Rotation ID | A `TMP_Text` to label the rotating knob marker ID. |

## See also

* [MarkerDial class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_dial.html)