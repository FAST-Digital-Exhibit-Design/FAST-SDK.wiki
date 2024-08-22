The **`AlignmentTransformSettings`** is a data structure to store [**`AlignmentTransform`**](Alignment-Transform) settings.

> [!Note]
> This data structure is used in the activity settings class that derives from [**`BaseSettings`**](Base-Settings).

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Name | The name of the [**`AlignmentTransform`**](Alignment-Transform).| | X |
| Position (x, y, z) | The position of the [**`AlignmentTransform`**](Alignment-Transform). | | X |
| Rotation (z) | The Z-axis rotation of the [**`AlignmentTransform`**](Alignment-Transform). | | X |
| Scale (xyz) | The scale of the [**`AlignmentTransform`**](Alignment-Transform). | | X |


## Example XML file

This is an example of the **`AlignmentTransformSettings`** section of the activity settings.

``` xml
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <!-- Other activity settings removed for brevity -->
  <alignmentSettings>
    <AlignmentTransformSettings name="Main Camera">
      <position x="0" y="0" z="0" />
      <rotation z="0" />
      <scale xyz="0" />
    </AlignmentTransformSettings>
  </alignmentSettings>
</ActivitySettings>
```

## See also

* [AlignmentTransformSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_alignment_transform_settings.html)