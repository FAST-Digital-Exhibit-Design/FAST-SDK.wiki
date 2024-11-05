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
> Use **`AssetFromFile`** to automatically switch the current language of an asset for you. When [**`Application`**](Application)**`.ChangeLanguage()`**, [**`Application`**](Application)**`.ChangeLanguageByIndex()`**, or [**`Application`**](Application)**`.ChangeLanguageByName()`** is called, any **`AssetFromFiles`** that exist when the Activity scene loaded, will automattically be reloaded in the new language.

> [!TIP]
> Derive from this class to create your own customized assets that load from the file system.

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

## Access the base filename

``` csharp
// Print the base file name for this asset.
Debug.Log(customAssetFromFile.baseFileName);

// An example of the output this code produces, if the full filename is 
// "FAST-QuizShow-Mars-EN-Player1-Join.png":
/*
    Player1-Join.png
*/
```

## Access the shared language name

``` csharp
// Print the language name for assets that are the same across all languages 
// and can be shared.
Debug.Log(FAST.AssetFromFile.kSharedLanguage);

// An example of the output this code produces:
/*
    Shared
*/
```

## Derive a custom **`AssetFromFile`**

The following example shows how to access and use the functions and fields inherited from **`AssetFromFile`** to implement a derived class.

> [!NOTE]
> The usage of **this** in the following example is meant to emphasize that the fields are inherited from **`AssetFromFile`**. This extra context is redundant and not needed when writing your own code.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEditor;
using FAST;
using System.IO;

public class CustomAssetFromFile : AssetFromFile
{
    // Add custom fields

    // A generic Unity asset, like an asset in a custom file format
    [SerializeField]
    private DefaultAsset customAsset;

    // An array data
    public byte[] customData;

#if UNITY_EDITOR
    protected override void SetNameWithFileExtension()
    {
        // Add custom functionality to assign the baseFileName from
        // an existing asset in the Unity project.

        if (customAsset == null) {
            return;
        }

        this.baseFileName = Path.GetFileName(AssetDatabase.GetAssetPath(customAsset.GetInstanceID()));
        UnityEditor.SceneManagement.EditorSceneManager.MarkSceneDirty(gameObject.scene);
    }
#endif

    public override void Load(string language)
    {
        // Add custom loading functionality

        if (this.isSharedByAllLanguages) {
            language = AssetFromFile.kSharedLanguage;
        }

        var assets = FAST.Application.assets;
        bool isAssetAvailable = false;
        if (assets.ContainsKey(language)) {
            this.UpdateFileName(language);
            if (assets[language].ContainsKey(this.fileName)) {
                isAssetAvailable = true;
            }
        }

        if (isAssetAvailable) {
            // *NOTE*
            // Accessing FAST.Application.assets to get custom data requires
            // a custom StartupLoader to parse and load the custom asset
            // into FAST.Application.assets. See the example after the warning 
            // below.
            customData = assets[language][fileName] as byte[];
        }
        else {
            customData = null;
        }
    }
}
```

> [!TIP]
> Include **`ImageSettings`** and a Context Menu callback to **`SetImageSettings()`** if you are loading some type of image asset that will be represented as a `Sprite`.

``` csharp
    // Include ImageSettings if you are loading some type of image asset
    // that will be represented as a Sprite. These settings act like import 
    // settings to initialize the Sprite correctly at runtime.
    //
    // Include a Context Menu callback so the values can be set from an
    // existing asset that was imported into the Unity project.
    [SerializeField,
    ContextMenuItem("Initialize Image and Sprite Settings", "SetImageSettings")]
    private ImageSettings imageSettings = new();

#if UNITY_EDITOR
    private void SetImageSettings()
    {
        // Get a reference to the Sprite that represents your custom image asset
        // and exists in the Unity project.
        //
        // FindObjectOfType<Sprite>() is just a placeholder. You'll use a function,
        // field, or other object reference to access the Sprite you need.
        Sprite sprite = FindObjectOfType<Sprite>();

        // Assign the ImageSettings based on the ImporterSettings of the Sprite.
        if (sprite != null) {
            TextureImporter importer = 
                AssetImporter.GetAtPath(
                AssetDatabase.GetAssetPath(
                    sprite.GetInstanceID())) as TextureImporter;
            TextureImporterSettings importSettings = new();
            importer.ReadTextureSettings(importSettings);
            imageSettings.spritePivot = importSettings.spritePivot;
            imageSettings.spritePixelsPerUnit = importSettings.spritePixelsPerUnit;
            imageSettings.spriteExtrude = importSettings.spriteExtrude;
            imageSettings.spriteMeshType = importSettings.spriteMeshType;
            imageSettings.spriteBorder = importSettings.spriteBorder;
        }
        else {
            imageSettings = new();
        }
    }
#endif
```
> [!WARNING]
> Accessing **`FAST.Application.assets`** to get custom data requires deriving a custom **`StartupLoader`** to parse and load the custom asset into **`FAST.Application.assets`**.

```csharp
using System.IO;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

public class CustomAssetLoader : StartupLoader
{
    [SerializeField]
    private string assetsPath;
    [SerializeField]
    private string skinPath;
    [SerializeField]
    private List<string> languagePaths;
    [SerializeField]
    private string skin;
    [SerializeField]
    private List<string> languages;

    protected override IEnumerator ExecuteLoad()
    {
        assetsPath = FAST.Application.assetsDirectory;
        skin = FAST.Application.skin;
        skinPath = Path.Combine(assetsPath, skin);
        AssetSettings settings = FAST.Application.settings.assetSettings;
        languages = new(settings.languages);

        // Remove the Shared language if it was listed in the settings so it 
        // isn't added as an available language that can be set. The Shared 
        // folder will be checked for before loading assets.
        if (languages.Contains(AssetFromFile.kSharedLanguage)) {
            languages.Remove(AssetFromFile.kSharedLanguage);
        }
        FAST.Application.languages = languages.ToArray();

        languagePaths = new(new string[languages.Count]);
        for (int i = 0; i < languages.Count; i++) {
            languagePaths[i] = Path.Combine(skinPath, languages[i]);
        }

        // Check for Shared folder and add it as a language to load assets from,
        // if it exists.
        string sharedLanguagePath = Path.Combine(
            skinPath, AssetFromFile.kSharedLanguage);

        if (Directory.Exists(sharedLanguagePath)) {
            languages.Add(AssetFromFile.kSharedLanguage);
            languagePaths.Add(sharedLanguagePath);
        }

        loadingTitle = $"Loading custom assets . . .";
        Debug.Log($"\n{loadingTitle}");
        loadingMessage = "";
        Debug.Log($"{loadingMessage}");
        loadingEvent.Invoke(loadingTitle, loadingMessage);

        yield return new WaitForSecondsRealtime(loadingMessageDuration);

        // Load custom assets for each language
        for (int i = 0; i < languages.Count; i++) {
            List<string> filePaths = new();

            // Load custom assets
            filePaths.Clear();
            filePaths.AddRange(Directory.GetFiles(languagePaths[i], 
                "*.customFormat", SearchOption.AllDirectories));
            Debug.LogFormat($"Number of custom asset files: {filePaths.Count}");

            foreach (string filePath in filePaths) {
                string fileName = Path.GetFileName(filePath);
                loadingMessage = $"Custom asset file: {filePath}";
                Debug.Log($"{loadingMessage}");
                loadingEvent.Invoke(loadingTitle, loadingMessage);

                WWW fileRequest = new WWW("file:///" + filePath);
                yield return fileRequest;

                if (fileRequest.error != null) {
                    errorTitle = "File not accessible!";
                    if (string.IsNullOrEmpty(settings.replacementErrorMessage)) {
                        errorMessage = $"The {fileName} file cannot be read." +
                            $"It is expected within the {languages[i]} folder " + 
                            $"where this application is installed: \n\t" +
                            $"{FAST.Application.activityDirectory}\n\t\tAssets" +
                            $"\n\t\t\t{skin}\n\t\t\t{languages[i]}";
                    }
                    else {
                        errorMessage = settings.replacementErrorMessage;
                    }
                    errorMessage = settings.prefixErrorMessage + errorMessage + 
                    settings.suffixErrorMessage;
                    Debug.LogError($"\nERROR\n{errorTitle}\n{errorMessage}\n" +
                        $"{fileRequest.error}\n");
                    errorEvent.Invoke(errorTitle, errorMessage);
                    yield break;
                }
                // Update the assets dictionary with the custom asset data
                FAST.Application.assets[languages[i]].Add(
                    fileName, fileRequest.bytes);
            }
        }
        successEvent.Invoke();
    }
}
```

## Manually load an **`AssetFromFile`**

> [!NOTE]
> You generally should not need to manually call **`AssetFromFile.Load()`**. When [**`Application`**](Application)**`.ChangeLanguage()`**, [**`Application`**](Application)**`.ChangeLanguageByIndex()`**, or [**`Application`**](Application)**`.ChangeLanguageByName()`** is called, any **`AssetFromFiles`** that existed when the Activity scene loaded will automattically be reloaded in the new language.

``` csharp
// Manually load a CustomAssetFromFile, which derives from AssetFromFile
customAssetFromFile.Load(FAST.Application.language);
```

## See also

* [AssetFromFile class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_asset_from_file.html)