The **`MarkerData`** is a data structure to store marker tracking data.

> [!Note]
> This data structure is used in [**`MarkerTrackingSystem`**](Marker-Tracking-System) and the [**`MarkerTool`**](Marker-Tool) derived classes. 

![Screenshot of MarkerData component in Inspector](images/MarkerData-Inspector.png)

## Properties
| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Id | The ID number encoded by the pattern on the tracked marker. | X | |
| X | The normalized X-coordinate of the marker position after it has been filtered/smoothed. This value is normalized `[0, 1]` where `1` is the width of the tracking area. | X | |
| Y | The normalized Y-coordinate of the marker position after it has been filtered/smoothed. This value is normalized `[0, 1]` where `1` is the height of the tracking area. | X | |
| Angle | The orientation angle of the marker after it has been filtered/smoothed. This value is measured in degrees. | X | |
| Size | The normalized diameter of the marker after it has been filtered/smoothed. This value is normalized `[0, 1]` where `1` is the area (width * height) of the tracking area. | X | |
| Raw X | The raw normalized X-coordinate of the marker position before it has been filtered/smoothed. This value is normalized `[0, 1]` where `1` is the width of the tracking area.| X | |
| Raw Y | The raw normalized Y-coordinate of the marker position before it has been filtered/smoothed. This value is normalized `[0, 1]` where `1` is the height of the tracking area. | X | |
| Raw Angle | The raw orientation of the marker before it has been filtered/smoothed. This value is measured in degrees. | X | |
| Raw Size | The raw diameter of the marker position before it has been filtered/smoothed. This value is normalized `[0, 1]` where `1` is the area (width * height) of the tracking area. | X | |
| Time Received | The timestamp of when the marker data was recieved, measured is seconds since the beginning of the application. | X | |
| Tracking State | The tracking state of the marker, such as **`Tracked`**, **`Inferred`**, or **`NotTracked`**. | X | |
| └ Not Tracked | The marker is not tracked and hasn't been tracked for more than the [**`MarkerTrackingSystem`**](Marker-Tracking-System)**`.trackingTimeout`** period. | X | |
| └ Inferred | The marker is not tracked, but it is probably temporary occlusion and the last known tracking data will be provided. The state is considered temporary occlusion because the marker was last tracked less than the [**`MarkerTrackingSystem`**](Marker-Tracking-System)**`.trackingTimeout`** period. | X | |
| └ Tracked | The marker is tracked. | X | |

## See also

* [MarkerData class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_data.html)