The **`MarkerObject`** component is a predefined tool for a tangible object. 
A tangible object is a physical object that uses 1 or more markers to track 
the object's position and rotation. Use the **Marker Object Prefab** to 
instantiate this tool with default attributes and assignments for 1 marker.

![Screenshot of MarkerObject component in Inspector](images/MarkerObject-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [MarkerTool](Marker-Tool)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Value | Identifies this tangible object. | | |
| Object Markers | The tracking data for the markers used by this tangible object. | | |
| Object Point Images | UI `Images` to visualize the position of markers used by this tangible object. This will already be assigned if you use the **Marker Object Prefab**. | | |
| Object Id Text | UI `TMP_Text` to label the IDs of the markers used by this tangible object. This will already be assigned if you use the **Marker Object Prefab**. | | |
| Object Labels Transform | The parent UI RectTransform that contains the label text for this tangible object. This will already be assigned if you use the **Marker Object Prefab**. | | |
| Object Name Text | UI `TMP_Text` to label the name of this tangible object based on the name of the `GameObject` this script is attached to. This will already be assigned if you use the **Marker Object Prefab**. | | |

## Marker Object Prefab

![Screenshot of MarkerObjectPrefab component in Hierarchy](images/MarkerObjectPrefab-Hierarchy.png)

You can add a pre-configured **`MarkerObject`** component with 1 marker 
using the **Marker Object Prefab** found in your Unity project under 
**Packages/FAST SDK/Runtime/Marker Tracking/Marker Tools**. Drag and drop 
it into your scene hierarchy.

> [!IMPORTANT]
> When using the **Marker Object Prefab**, you still need to assign 
> the **`MarkerTool.trackingSystem`** property.

<!-- TODO: Prefab needs to be changed to it has text for Name, marker IDs, and object value -->

| Game Object | Description |
| :--- | :--- |
| Marker Object Prefab | An instance of the **`MarkerObject`** component. |
| Name | A `TMP_Text` to label the name of this tangible object. |
| Point | An `Image` to visualize the marker position. |
| Value | A `TMP_Text` to label the marker ID. |

## See also

* [MarkerObject class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_object.html)