The **`AssetSettings`** is a data structure to store store [**`AssetFromFile`**](Asset-From-File) 
and [**`AssetsLoader`**](Assets-Loader) settings.

> [!Note]
> This data structure is used in the activity settings class that derives from [**`BaseSettings`**](Base-Settings).

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Languages | The list of languages available in this activity. | | X |
| Prefix File Name | A `string` that will be added to the front of the [**`AssetFromFile`**](Asset-From-File)**`.baseFileName`** at runtime. | | X |
| Suffix File Name | A `string` that will be inserted to the end of the [**`AssetFromFile`**](Asset-From-File)**`.baseFileName`**, but before the extension, at runtime. | | X |
| Prefix Error Message | A message that will be added before the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |
| Replacement Error Message | A message that will replace the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |
| Suffix Error Message | A message that will be added after the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |

## Access the asset settings

``` csharp
ActivitySettings activitySettings = FAST.Application.settings;
AssetSettings assetSettings = activitySettings.assetSettings;
```

## Example XML file

This is an example of the **`AssetSettings`** section of the activity settings.
``` xml
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <!-- Other activity settings removed for brevity -->
  <assetSettings>
    <languages>
      <string>EN</string>
      <string>ES</string>
    </languages>
    <prefixFileName>#Skin-#Language-</prefixFileName>
    <suffixFileName />
    <prefixErrorMessage />
    <replacementErrorMessage />
    <suffixErrorMessage />
  </assetSettings>
</ActivitySettings>
```

## Using filename hashtags

If you use the following designated hashtags in the **`AssetSettings.prefixFileName`** 
or **`AssetSettings.suffixFileName`**, they will automatically be replaced 
with the correct `string` at runtime. This can be convenient for using a 
consistent file naming convention.

| Hashtag | Description |
| :--- | :--- |
| #Language | Use this `string` to be replaced with the [**`Application`**](Application)**`.language`** at runtime. |
| #ProductName | Use this `string` to be replaced with the `UnityEngine.Application.productName` at runtime. |
| #Skin | Use this `string` to be replaced with the [**`Application`**](Application)**`.skin`** at runtime. |

## See also

* [AssetSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_asset_settings.html)