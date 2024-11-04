The **`AlignmentRectTransformSettings`** is a data structure to store [**`AlignmentRectTransform`**](Alignment-Rect-Transform) settings.

> [!Note]
> This data structure is used in the activity settings class that derives from [**`BaseSettings`**](Base-Settings).

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`AlignmentTransformSettings`**](Alignment-Transform-Settings)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Size (x, y) | The size of the [**`AlignmentRectTransform`**](Alignment-Rect-Transform). | | X |

## Access the alignment rect transform settings

``` csharp
ActivitySettings activitySettings = FAST.Application.settings;
AlignmentRectTransformSettings alignmentRectTransformSettingsToAccess;

// Access alignment settings by index
if (activitySettings.alignmentSettings[0].GetType().Equals(typeof(AlignmentRectTransformSettings))) {
    alignmentRectTransformSettingsToAccess = activitySettings.alignmentSettings[0] as AlignmentRectTransformSettings;
}

// Find alignment settings by name
// The name of each alignment transform is specified in the settings file
string nameToFind = "2D Object";

// Option 1: Using a foreach loop
foreach (var alignmentTransformSettings in activitySettings.alignmentSettings) {
    if (alignmentTransformSettings.name.Equals(nameToFind) && 
        alignmentTransformSettings.GetType().Equals(typeof(AlignmentRectTransformSettings))) {
        alignmentRectTransformSettingsToAccess = alignmentTransformSettings as AlignmentRectTransformSettings;
    }
}

// Option 2: Using LINQ
alignmentRectTransformSettingsToAccess = activitySettings.alignmentSettings.Single(
    x => x.name.Equals(nameToFind) && 
    x.GetType().Equals(typeof(AlignmentRectTransformSettings))) as AlignmentRectTransformSettings;
```

## Example XML file

This is an example of the **`AlignmentRectTransformSettings`** section of the activity settings.

``` xml
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <!-- Other activity settings removed for brevity -->
  <alignmentSettings>
    <AlignmentRectTransformSettings name="Scanner-Progress.png">
      <position x="0" y="0" z="0" />
      <rotation z="0" />
      <scale xyz="0" />
      <size x="0" y="0" />
    </AlignmentRectTransformSettings>
  </alignmentSettings>
</ActivitySettings>
```

## See also

* [AlignmentRectTransformSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_alignment_rect_transform_settings.html)