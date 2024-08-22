The **`AlignmentTransform`** component provides alignment adjustments to 
a `Transform` using offsets. Use this on a `GameObject` which may need to 
have its position, rotation, or scale adjusted at runtime. It is meant to 
be used with the **Alignment Tool Prefab** and [**`AlignmentTransformSettings`**](Alignment-Transform-Settings) 
to load, edit, and save transform offsets.

![Screenshot of AlignmentTransform component in Inspector](images/AlignmentTransform-Inspector.png)

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Drawing Camera | The camera to render the **Alignment Tool** visual highlight, label, and bounding box to. | | |
| Offset Position | The offset added to the **`AlignmentTransform.initialPosition`**. This value is saved/loaded using [**`AlignmentTransformSettings`**](Alignment-Transform-Settings). | | X |
| Offset Rotation | The Z-axis offset added to the **`AlignmentTransform.initialRotation`**. This value is saved/loaded using [**`AlignmentTransformSettings`**](Alignment-Transform-Settings). | | X |
| Offset Scale | The uniform offset added to the **`AlignmentTransform.initialScale`**. This value is saved/loaded using [**`AlignmentTransformSettings`**](Alignment-Transform-Settings). | | X |
| Initial Position | The initial position at runtime, which is set in the Editor. | X | |
| Initial Rotation | The initial rotation at runtime, which is set in the Editor. | X | |
| Initial Scale | The initial scale at runtime, which is set in the Editor. | X | |

## See also

* [AlignmentTransform class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_alignment_transform.html)