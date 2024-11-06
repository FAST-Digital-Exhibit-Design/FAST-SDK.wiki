> [!CAUTION]
> **`SpriteFromFile`** is not available yet, but will be added to the SDK soon.

The **`SpriteFromFile`** is a class to help use an image asset loaded from the 
file system for the current skin in multiple languages. The image asset is 
imported as a Sprite.

![Screenshot of SpriteFromFile component in Inspector](images/SpriteFromFile-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`AssetFromFile`**](Asset-From-File)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Sprite | The Sprite that the image asset is loaded into. | X | |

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

## Access the sprite

``` csharp
// Print the name of the sprite loaded from file
Sprite sprite = spriteFromFile.sprite;
Debug.Log(sprite.name);

// An example of the output this code produces:
/*
    Demo-EN-Info.png
*/
```

## See also

* [SpriteFromFile class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_sprite_from_file.html)
* [More info about image files in Unity](https://docs.unity3d.com/Manual/AssetTypes.html)