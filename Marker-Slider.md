The **`MarkerSlider`** component is a predefined tool for a slider. This 
is a physical slider with a knob that moves along a track. One marker is 
placed at the beginning of the slider track and another marker is placed 
at the end of the slider track. Both markers must be visible at some point 
to determine the slider track length, but after that only one of these 
reference markers needs to be visible while the slider is in use. A third 
marker is placed on the knob that slides on the track and must also always 
be visible. Use the **Marker Slider Prefab** to instantiate this tool with 
default attributes and assignments.

![Screenshot of MarkerSlider component in Inspector](images/MarkerSlider-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [MarkerTool](Marker-Tool)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Value | Identifies the slider position as normalized value in the range `[0, 1]`. | | |
| Slider Length | The X-coordinate distance from the reference marker to the knob marker when at the beginning of the slider. | | |
| Start Marker | The tracking data for the slider start reference marker. | | |
| End Marker | The tracking data for the slider end reference marker. | | |
| Knob Marker | The tracking data for the knob marker. | | |
| Start Point Image | UI `Image` to visualize the position of the slider start reference marker. | | |
| Start Id Text| UI `TMP_Text` to label the ID of the slider start reference marker. | | |
| End Image | UI `Image` to visualize the position of the slider end reference marker. | | |
| End Id Text | UI `TMP_Text` to label the ID of the slider end reference marker. | | |
| Knob Image | UI `Image` to visualize the position of the knob marker. | | |
| Knob Id Text | UI `TMP_Text` to label the ID of the knob marker. | | |
| Value Text | UI `TMP_Text` to label the **`MarkerSlider.value`**. | | |
| Slide Area Image | UI `Image` to visualize the track the knob slides along. | | |

## Marker Slider Prefab

![Screenshot of MarkerSliderPrefab component in Hierarchy](images/MarkerSliderPrefab-Hierarchy.png)

You can add a pre-configured **`MarkerSlider`** component with 1 marker 
using the **Marker Slider Prefab** found in your Unity project under 
**Packages/FAST SDK/Runtime/Marker Tracking/Marker Tools**. Drag and drop 
it into your scene hierarchy.

> [!IMPORTANT]
> When using the **Marker Slider Prefab**, you still need to assign 
> the **`MarkerTool.trackingSystem`** property.

| Game Object | Description |
| :--- | :--- |
| Marker Slider Prefab | An instance of the **`MarkerSlider`** component. |
| Start Point | An `Image` to visualize the slider start reference marker position. |
| Start ID | A `TMP_Text` to label the slider start reference marker ID. |
| Slide Area | An `Image` to visualize the slide area start, track, and end. |
| Slider Label | A `TMP_Text` to label the type of tool. |
| End Point | An `Image` to visualize the slider end reference marker position. |
| End ID | A `TMP_Text` to label the slider end reference marker ID. |
| Knob Point | An `Image` to visualize the knob marker position. |
| Knob ID | A `TMP_Text` to label the knob marker ID. |
| Value | A `TMP_Text` to label the **`MarkerSlider.value`**. |

## See also

* [MarkerSlider class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_marker_slider.html)