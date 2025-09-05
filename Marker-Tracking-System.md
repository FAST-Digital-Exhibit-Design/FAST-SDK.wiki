The **`MarkerTrackingSystem`** component manages marker tracking in terms 
of receiving, filtering, storing, accessing, and visualizing the marker 
data. Use the **Marker Tracking System Prefab** to instantiate a 
**`MarkerTrackingSystem`** with default attributes and assignments.

![Screenshot of MarkerTrackingSystem component in Inspector](images/MarkerTrackingSystem-Inspector.png)

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Udp Connection | The [**`UdpConnection`**](Udp-Connection) to receive marker tracking data from. | | X |
| Tracking Area | The `RectTransform` that represents the marker tracking area. This will already be assigned if you use the **Marker Tracking System Prefab**. Specifying the tracking area as a `RectTransform` allows an [**`AlignmentRectTransform`**](Alignment-Rect-Transform) to be used where the size is specified in the activity settings XML file. | | |
| Tracking Timeout | The amount of time in seconds before the marker tracking changes from [**`MarkerData`**](Marker-Data)**`.TrackingState.Inferred`** to [**`MarkerData`**](Marker-Data)**`.TrackingState.NotTracked`** when a marker isn't detected. | | |
| Position Filter Amount | The amount of filtering to apply to the marker position and size. `0` is the new raw position/size and `1` is the previous filtered position/size. Any value in between is linearly interpolated. | | |
| Rotation Filter Amount | The amount of filtering to apply to the marker orientation. `0` is the new raw orientation and `1` is the previous filtered orientation. Any value in between is linearly interpolated. | | |
| Is Draw Markers | Set to `true` if the tracked markers should be visualized. | | |
| Max Num Markers| The maximum number of markers that this marker tracking system can track. This value can be found in the **FAST Computer Vision** app, but the default is `24`. | | X |
| Marker Parent | The parent GameObject where Marker Prefabs will be added at runtime to visualize the markers. This will already be assigned if you use the **Marker Tracking System Prefab**. | | |
| Marker Prefab | The prefab to use as a visualization of a marker at runtime. This will already be assigned as the **Marker Prefab** found in **Packages/FAST SDK/Runtime/Marker Tracking** if you use the **Marker Tracking System Prefab**. | | |
| Markers | The array of marker visualization `GameObjects` instantiated from **`MarkerTrackingSystem.markerPrefab`** at runtime. | X | |
| Marker Data LUT | The most recently recieved marker tracking data ordered by [**`MarkerData`**](Marker-Data)**`.id`**. | X | |

## Marker Tracking System Prefab

![Screenshot of MarkerTrackingSystemPrefab component in Hierarchy](images/MarkerTrackingSystemPrefab-Hierarchy.png)

You can add a pre-configured **`MarkerTrackingSystem`** component using 
the **Marker Tracking System Prefab** found in your Unity project under 
**Packages/FAST SDK/Runtime/Marker Tracking**. Drag and drop it into your 
scene at the root to use it.

> [!IMPORTANT]
> When using the **Marker Tracking System Prefab**, you still need to assign 
> the **`MarkerTrackingSystem.udpConnection`** property using the [**`MarkerTrackingSettings`**](Marker-Tracking-Settings).

| Game Object | Description |
| :--- | :--- |
| Marker Tracking System Prefab | An instance of the **`MarkerTrackingSystem`** component. |
| Marker Canvas | A seperate UI `Canvas` to draw visualizations of tools and markers. |
| Tracking Area | A `RectTransform` that represents the marker tracking area with an [**`AlignmentRectTransform`**](Alignment-Rect-Transform) component already added. |
| Targets | A parent used for organization to group together `GameObjects` that are hit points or targets for interaction with markers or tools. |
| Markers | A parent used for organization to group together all instances of the **Marker Prefab** for visualization. |
| Tools | A parent used for organization to group together all instances of [**`MarkerTools`**](Marker-Tool). |

## See also

* [MarkerTrackingSystem class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_tracking_system.html)