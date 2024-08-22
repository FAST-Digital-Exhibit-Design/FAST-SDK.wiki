The **`AssetFromFile`** is a base class to help use an asset loaded from the 
file system for the current skin in multiple languages. Assets are stored 
in the [**`Application`**](Application)**`.assets`** dictionary. This class will retrieve the 
asset by looking it up in the dictionary using **`AssetFromFile.Load()`** 
and **`AssetFromFile.fileName`**.

> [!NOTE]
> Only one skin can be loaded at a time, but you can load multiple languages 
> at once. Loading files at runtime, allows you to change the content skin 
> for a template experience without any programming or rebuilding the executable.

> [!TIP]
> Use **`AssetFromFile`** to automatically switch the current language of an 
> asset for you. When [**`Application`**](Application)**`.ChangeLanguage()`**, [**`Application`**](Application)**`.ChangeLanguageByIndex()`**, 
> or [**`Application`**](Application)**`.ChangeLanguageByName()`** is called, any **`AssetFromFiles`** 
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

> [!CAUTION]
> If you don't include the file extension in the **`AssetFromFile.baseFileName`**, the asset won't be able to load.

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Base File Name | The name of the asset with the file extension, but without the prefix or suffix. | | |
| Is Shared By All Languages | Set to `true` if this asset is the same across all languages and can be shared.| | |
| Prefix File Name | A string loaded from [**`AssetSettings`**](Asset-Settings) that will be added to the front of the **`AssetFromFile.baseFileName`** at runtime. | | X |
| Suffix File Name | A string loaded from [**`AssetSettings`**](Asset-Settings) that will be inserted to the end of the **`AssetFromFile.baseFileName`**, but before the extension, at runtime. | | X |
| File Name | The full file name combined from the **`AssetFromFile.prefixFileName`**, **`AssetFromFile.baseFileName`**, and **`AssetFromFile.suffixFileName`** at runtime. | X | |

## Using filename hashtags

If you use the following designated hashtags in the [**`AssetSettings`**](Asset-Settings)**`.prefixFileName`** 
or [**`AssetSettings`**](Asset-Settings)**`.suffixFileName`**, they will automatically be replaced 
with the correct `string` at runtime. This can be convenient for using a 
consistent file naming convention.

| Hashtag | Description |
| :--- | :--- |
| #Language | Use this `string` to be replaced with the [**`Application`**](Application)**`.language`** at runtime. |
| #ProductName | Use this `string` to be replaced with the `UnityEngine.Application.productName` at runtime. |
| #Skin | Use this `string` to be replaced with the [**`Application`**](Application)**`.skin`** at runtime. |

## See also

* [AssetFromFile class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_asset_from_file.html)