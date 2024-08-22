The **`MarkerTool`** is a base class to define marker-based tools and 
interactions.

Derive from this class to make your own custom marker-based tools and 
interactions, or use one of the 7 pre-defined tools.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

public class CustomMarkerTool : MarkerTool
{
    // Add custom functions and attributes

    void Update()
    {
        // Add custom functionality to read the marker data
        // and update the behavior/state of the tool.
    }

    protected override void DrawTool()
    {
        // Add custom functionality to draw the behavior/state of the tool.
    }

}
```

![Screenshot of MarkerTool component in Inspector](images/MarkerTool-Inspector.png)

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Is Draw Tool | Set to `true` if the tool should be visualized. | | |
| Is Tracked | Returns `true` when enough of the markers that compose the tool are tracked for the tool to function. | X | |
| Marker Ids | The IDs of the markers to use for this tool. | | |
| Tracking System | The [**`MarkerTrackingSystem`**](Marker-Tracking-System) providing the marker data for this tool. | | |
| Canvas Group | The `CanvasGroup` to control the visualization of this tool. This is primarily used to turn the visualization on/off, but you could also control the transparency using `CanvasGroup.alpha`. | | |

<!-- TODO: Add info about how to create a custom tool where the transform 
pivot + anchors, canvas group, and child elements need to be configured. -->

## See also

* [MarkerTool class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_tool.html)