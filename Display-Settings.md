The **`DisplaySettings`** is a data structure to store [**`DisplayLoader`**](Display-Loader) settings.

> [!Note]
> This data structure is used in the activity settings class that derives from [**`BaseSettings`**](Base-Settings). 

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Number Of Displays | The number of displays required to run the activity. | | X |
| Number Of Logs | The number of logs to save before overwriting the oldest one. | | X |
| Prefix Error Message | A message that will be added before the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |
| Replacement Error Message | A message that will replace the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |
| Suffix Error Message | A message that will be added after the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |

## Access the display settings

``` csharp
ActivitySettings activitySettings = FAST.Application.settings;
DisplaySettings displaySettings = activitySettings.displaySettings;
```

## Example XML file

This is an example of the **`DisplaySettings`** section of the activity settings.

``` xml
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <!-- Other activity settings removed for brevity -->
  <displaySettings>
    <numberOfDisplays>1</numberOfDisplays>
    <prefixErrorMessage />
    <replacementErrorMessage />
    <suffixErrorMessage />
  </displaySettings>
</ActivitySettings>
```

## See also

* [DisplaySettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_display_settings.html)