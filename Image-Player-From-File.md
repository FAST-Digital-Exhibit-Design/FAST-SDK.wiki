The **`ImagePlayerFromFile`** is a class to help use an image sequence asset 
loaded from the file system for the current skin in multiple languages. 
The image sequence asset is automatically assigned to an [**`ImagePlayer`**](Image-Player)**`.sprites`**.

> [!NOTE]
> This script requires an `Image` and [**`ImagePlayer`**](Image-Player) component, which will be added 
if they don't exist on the `GameObject`.

![Screenshot of ImagePlayerFromFile component in Inspector](images/ImagePlayerFromFile-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`AssetFromFile`**](Asset-From-File)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Image Player | The Image Player component that the image sequence asset is loaded into. If no Image Player is assigned in the Inspector, it will be retrieved at runtime during `Awake()`. | X | |

The following settings control how the image is loaded and its `Sprite` is created:

| Property | Description |
| :--- | :--- |
| Image Settings| Stores the image file import settings used by the Unity Editor. It ensures that the image settings used when loading from file at runtime will match the import settings used by the Editor. |
| └ Load Image At Native Size | Set to `true` if the image should be loaded at its native pixel domensions. |
| └ Sprite Pivot | Pivot point of the `Sprite` relative to its graphic's rectangle. Same as `TextureImporterSettings.spritePivot`. |
| └ Sprite Pixels Per Unit | The number of pixels in the `Sprite` that correspond to one unit in world space. Same as `TextureImporterSettings.spritePixelsPerUnit.` |
| └ Sprite Extrude | The number of blank pixels to leave between the edge of the graphic and the mesh. Same as `TextureImporterSettings.spriteExtrude.` |
| └ Sprite Mesh Type | The type of Mesh that Texture Importer generates for a `Sprite`. Same as `TextureImporterSettings.spriteMeshType`. |
| └ Sprite Border | Border sizes of the generated `Sprites`. Same as `TextureImporterSettings.spriteBorder.` |

## Supported image formats

| Format | Extensions |
| :--- | :--- |
| Joint Photographic Experts Group (JPEG) | .jpg / .jpeg |
| Portable Network Graphics (PNG) | .png |

<!-- TODO: Add support to SDK for: BMP, TIF, TGA, PSD -->

## See also

* [ImagePlayerFromFile class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_image_player_from_file.html)
* [More info about image files in Unity](https://docs.unity3d.com/Manual/AssetTypes.html)