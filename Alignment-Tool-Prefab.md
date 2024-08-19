You can add a user interface to manage the alignment of `GameObjects` that 
have an **`AlignmentTransform`** or **`AlignmentRectTransform`** component 
using the **Alignment Tool Prefab** found in your Unity project under 
**Packages/FAST SDK/Runtime/Transform Alignment/Alignment Tool**. Drag 
and drop it into your scene at the root to use it.

![Screenshot of Alignment Tool Prefab asset in Hierarchy](images/AlignmentToolPrefab-Hierarchy.png)

## Components
| Component | Configuration |
| :--- | :--- |
| Key Binding | Default key press to show/hide the **Alignment Tool** window.|
| Alignment Window | The GUI window for the **Alignment Tool**. Instructions for using the tool are provided in the window. |
| Alignment Visuals | Highlights the active `GameObject` by showing its bounding box, name, and world X,Y axes. |