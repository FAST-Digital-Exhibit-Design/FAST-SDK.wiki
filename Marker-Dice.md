The **`MarkerDice`** component is a predefined tool for a 6-sided dice. 
The dice is a physical cube with a marker on each side. You could make a 
dice with a different number of sides, but it must be designed so that 
only one marker is visible to the camera and tracked at a time. 
Use the **Marker Dice Prefab** to instantiate this tool with default 
attributes and assignments for 6 markers.

![Screenshot of MarkerDice component in Inspector](images/MarkerDice-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [MarkerTool](Marker-Tool)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Value | Identifies the side of the dice that is currently being tracked. | | |
| Dice Values | The identifiers to use for each side of the dice when that side is being tracked. | | |
| Dice Markers | The tracking data for the markers used by this dice. | | |
| Dice Point Images | UI `Image` to visualize the positions of the markers used by this dice. | | |
| Dice Id Texts| UI `TMP_Text` to label the IDs of the markers used by this dice. | | |
| Dice Value Text | UI `TMP_Text` to label the **`MarkerDice.value`**. | | |

## Marker Dice Prefab

![Screenshot of MarkerDicePrefab component in Hierarchy](images/MarkerDicePrefab-Hierarchy.png)

You can add a pre-configured **`MarkerDice`** component with 1 marker 
using the **Marker Dice Prefab** found in your Unity project under 
**Packages/FAST SDK/Runtime/Marker Tracking/Marker Tools**. Drag and drop 
it into your scene hierarchy.

> [!IMPORTANT]
> When using the **Marker Dice Prefab**, you still need to assign 
> the **`MarkerTool.trackingSystem`** property.

| Game Object | Description |
| :--- | :--- |
| Marker Dice Prefab | An instance of the **`MarkerDice`** component. |
| Side 1 Point | An `Image` to visualize the marker position for side 1. |
| Side 1 (ID) | A `TMP_Text` to label the marker ID for side 1. |
| Side 2 Point | An `Image` to visualize the marker position for side 2. |
| Side 2 (ID) | A `TMP_Text` to label the marker ID for side 2. |
| Side 3 Point | An `Image` to visualize the marker position for side 3. |
| Side 3 (ID) | A `TMP_Text` to label the marker ID for side 3. |
| Side 4 Point | An `Image` to visualize the marker position for side 4. |
| Side 4 (ID) | A `TMP_Text` to label the marker ID for side 4. |
| Side 5 Point | An `Image` to visualize the marker position for side 5. |
| Side 5 (ID) | A `TMP_Text` to label the marker ID for side 5. |
| Side 6 Point | An `Image` to visualize the marker position for side 6. |
| Side 6 (ID) | A `TMP_Text` to label the marker ID for side 6. |
| Value | A `TMP_Text` to label the **`MarkerDice.value`**. |
| Dice Label | A `TMP_Text` to label the type of tool. |

## See also

* [MarkerDice class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_dice.html)