The **`AssetsLoader`** component loads image, video, and audio assets from 
the Assets folder where this activity is installed on startup. The assets 
for the current skin and available languages specified in the [**`AssetSettings`**](Asset-Settings) 
are loaded into [**`Application`**](Application)**`.assets`**.

![Screenshot of AssetsLoader component in Inspector](images/AssetsLoader-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`StartupLoader`**](Startup-Loader)

The following properties are automatically filled in at runtime:

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Assets Path | The path to the Assets folder where this activity is installed. | X | |
| Skin Path | The path to the current skin folder where this activity is installed. | X | |
| Language Paths | The paths to the available language folders where this activity is installed. | X | |
| Skin | The current skin for the activity. | | X |
| Languages | The available languages for the activity. | | X |


## See also

* [AssetsLoader class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_assets_loader.html)