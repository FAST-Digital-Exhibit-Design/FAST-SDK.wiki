The `AssetsLoader` component loads image, video, and audio assets from 
the Assets folder where this activity is installed on startup. The assets 
for the current skin and available languages specified in the `AssetSettings` 
are loaded into `Application.assets`.

![Screenshot of AssetsLoader component in Inspector](images/AssetsLoader-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [Startup Loader](Startup-Loader)

The following properties are automatically filled in at runtime:

| Property | Description |
| :--- | :--- |
| Assets Path | The path to the Assets folder where this activity is installed. |
| Skin Path | The path to the current skin folder where this activity is installed. |
| Language Paths | The paths to the available language folders where this activity is installed. |
| Skin | The current skin for the activity. |
| Languages | The available languages for the activity. |


## See also

* [AssetsLoader class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_assets_loader.html)