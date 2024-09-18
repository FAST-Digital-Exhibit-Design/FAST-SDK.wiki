The **`TextureFromFile`** is a class to help use an image asset loaded from the 
file system for the current skin in multiple languages. The image asset is 
imported as a `Texture2D`.

![Screenshot of TextureFromFile component in Inspector](images/TextureFromFile-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`AssetFromFile`**](Asset-From-File)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Texture | The `Texture2D` that the image asset is loaded into. | X | |

## Supported image formats

| Format | Extensions |
| :--- | :--- |
| Joint Photographic Experts Group (JPEG) | .jpg / .jpeg |
| Portable Network Graphics (PNG) | .png |

<!-- TODO: Add support to SDK for: BMP, TIF, TGA, PSD -->

## See also

* [TextureFromFile class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_texture_from_file.html)
* [More info about image files in Unity](https://docs.unity3d.com/Manual/AssetTypes.html)