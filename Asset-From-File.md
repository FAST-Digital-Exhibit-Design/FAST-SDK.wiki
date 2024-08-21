The `AssetFromFile` is a base class to help use an asset loaded from the 
file system for the current skin in multiple languages. Assets are stored 
in the `Application.assets` dictionary. This class will retrieve the 
asset by looking it up in the dictionary using `AssetFromFile.Load()` 
and `AssetFromFile.fileName`.

> [!NOTE]
> Only one skin can be loaded at a time, but you can load multiple languages 
> at once. Loading files at runtime, allows you to change the content skin 
> for a template experience without any programming or rebuilding the executable.

> [!TIP]
> Use `AssetFromFile` to automatically switch the current language of an 
> asset for you. When `Application.ChangeLanguage()`, `Application.ChangeLanguageByIndex()`, 
> or `Application.ChangeLanguageByName()` is called, any `AssetFromFiles` 
> that exist when the Activity scene loaded, will automattically be reloaded 
> in the new language.

Derive from this class to create your own customized assets that load from 
the file system.

``` csharp
using System.Collections;
using System.Collections.Generic;
using System.IO;
using UnityEngine;
using UnityEditor;
using FAST;

public class CustomAssetFromFile : AssetFromFile
{
    // Add custom attributes

#if UNITY_EDITOR
    override protected void SetNameWithFileExtension()
    {
        // Add custom functionality to assign the baseFileName from a corrersponding asset assigned
        // to a field on a Component
    }
#endif


    public override void Load(string language)
    {
        // Add custom loading functionality
    }
}
```

![Screenshot of AssetFromFile component in Inspector](images/AssetFromFile-Inspector.png)

## Properties

| Property | Description |
| :--- | :--- |
| Base File Name | The name of the asset with the file extension, but without the prefix or suffix. |
| Is Shared By All Languages | Set to `true` if this asset is the same across all languages and can be shared.|

The following properties are loaded from settings:

| Property | Description |
| :--- | :--- |
| Prefix File Name | A string loaded from `AssetSettings` that will be added to the front of the **Base File Name** at runtime. |
| Suffix File Name | A string loaded from `AssetSettings` that will be inserted to the end of the **Base File Name**, but before the extension, at runtime. |

The following properties are automatically filled in at runtime:

| Property | Description |
| :--- | :--- |
| File Name | The full file name combined from the **Prefix File Name**, **Base File Name**, and **Suffix File Name** at runtime. |

> [!CAUTION]
> * If you don't include the file extension in the **Base File Name**, the asset won't be able to load.

## Using filename hashtags

If you use the following designated hashtags in the **`AssetSettings.prefixFileName`** 
or **`AssetSettings.suffixFileName`**, they will automatically be replaced 
with the correct `string` at runtime. This can be convenient for using a 
consistent file naming convention.

| Hashtag | Description |
| :--- | :--- |
| #Language | Use this `string` to be replaced with the **`Application.language`** at runtime. |
| #ProductName | Use this `string` to be replaced with the `UnityEngine.Application.productName` at runtime. |
| #Skin | Use this `string` to be replaced with the **`Application.skin`** at runtime. |

## See also

* [AssetFromFile class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_asset_from_file.html)