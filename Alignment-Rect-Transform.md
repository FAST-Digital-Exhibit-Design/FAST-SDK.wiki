The **`AlignmentRectTransform`** component provides alignment adjustments to 
a `RectTransform` using offsets. Use this on a `GameObject` which may need to 
have its position, rotation, scale, or size adjusted at runtime. It is meant to 
be used with the **Alignment Tool Prefab** and [**`AlignmentRectTransformSettings`**](Alignment-Rect-Transform-Settings) 
to load, edit, and save transform offsets.

![Screenshot of AlignmentRectTransform component in Inspector](images/AlignmentRectTransform-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`AlignmentTransform`**](Alignment-Transform)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Offset Size | The offset added to the **`AlignmentRectTransform.initialSize`**. This value is saved/loaded using [**`AlignmentRectTransformSettings`**](Alignment-Rect-Transform-Settings). | | |
| Initial Size | The initial size at runtime, which is set in the Editor. | X | |
| Parent Canvas | The initial position at runtime, which is set in the Editor. | X | |

## See also

* [AlignmentRectTransform class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_alignment_rect_transform.html)