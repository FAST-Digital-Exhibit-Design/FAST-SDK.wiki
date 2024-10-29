The **`Application`** component provides access to FAST-related application 
runtime data through static methods.

Since the **`Application`** component is part of the **FAST Startup** scene 
and the **Startup Prefab**, you shouldn't need to manually add this component. 
Just be sure to verify that the properties are configured as desired.

> [!WARNING]
> The **`Application`** class name conflicts with `UnityEngine.Application`, so you 
> will need to fully qualify it as **`FAST.Application`** when accessing it in code.

![Screenshot of Application component in Inspector](images/Application-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`Singleton`**](Singleton)

| Property | Description |
| :--- | :--- |
| Hide Cursor | Set to `true` if the cursor should be hidden on startup. |

## Access directory paths

``` csharp
// Print the directory paths
Debug.Log(FAST.Application.activityDirectory);
Debug.Log(FAST.Application.applicationDirectory);
Debug.Log(FAST.Application.assetsDirectory);
Debug.Log(FAST.Application.logsDirectory);


// An example of the output this code produces:
/*
    FAST-SDK-Demo\Build\FAST-SDK-Demo\
    FAST-SDK-Demo\Build\FAST-SDK-Demo\Application
    FAST-SDK-Demo\Build\FAST-SDK-Demo\Assets
    FAST-SDK-Demo\Build\FAST-SDK-Demo\Logs
*/
```

## Access the current skin

``` csharp
// Print the current skin
Debug.Log(FAST.Application.skin);

// An example of the output this code produces:
/*
    Demo
*/
```

## Access the settings information

> [!NOTE]
> You generally should not need to manually call **`Application.ReadSettings()`** because the settings are automatically loaded on startup in the **`SettingsLoader`** class.

> [!WARNING]
> Any local references to **`Application.settings`** are invalidated when the settings are read or written, so it is recommended that you get a reference at the entry or re-entry to every function where you need to access the settings.

``` csharp
// Print the settings path
Debug.Log(FAST.Application.settingsPath);

// Read the settings from the file
bool readResult = FAST.Application.ReadSettings();

// Acquire a local reference to the settings
var settings = FAST.Application.settings;

// Print a custom settings value (must be declared in your settings class that 
// derives from FAST.BaseSettings and defined in your settings XML file)
Debug.Log(settings.myCustomValue);

// Modify a custom settings value
settings.myCustomValue = "This value has been modified.";

// Write the settings to the file
bool writeResult = FAST.Application.WriteSettings();

// An example of the output this code produces:
/*
    FAST-SDK-Demo\Build\FAST-SDK-Demo\Assets\Demo\Demo-settings.xml

    This is a demo.
*/
```

## Access the language information

We typically abbreviate our language names using an existing standard like [ISO 639](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) or [IETF BCP 47](https://en.wikipedia.org/wiki/IETF_language_tag). The [World Wide Web Consortium (W3C)](https://www.w3.org/International/articles/language-tags/) has some guidelines for best practices around using these codes and tags that may be helpful. Note, that we do vary the capitalization of language tags from the convention that W3C recommendations.

``` csharp
// Print the available languages
foreach (var language in FAST.Application.languages) {
    Debug.Log(language);
}

// Print the current language
Debug.Log(FAST.Application.language);

// Print the index of the current language in the array of available languages
Debug.Log(FAST.Application.languageIndex);

// An example of the output this code produces:
/*
    EN
    ES

    EN

    0
*/
```

## Change the current language

``` csharp
// Change to the next available language, wrapping around to the 1st language if the last language is reached
FAST.Application.ChangeLanguage(FAST.Application.ChangeLanguageMode.Next);

// Change to the previous available language, wrapping around to the last language if the 1st language is reached
FAST.Application.ChangeLanguage(FAST.Application.ChangeLanguageMode.Previous);

// Change to the language based on index in the list of available languages from the settings
// If the index exceeds the number of available languages, then the language stays the same
FAST.Application.ChangeLanguageByIndex(0);

// Change to the language based on its name
// If the name is not found in the available languages, then the language stays the same
FAST.Application.ChangeLanguageByName("EN");
```

## Manually access the assets from file

> [!NOTE]
> You should not need to manually access assets from file because each **`AssetFromFile`** class has Inspector properties and implementations that automatically load assets from file for you on startup, when the language changes, or using other convenience functions.

``` csharp
var assets = FAST.Application.assets;
string currentLanguage = FAST.Application.language;
string fileName = "";

// Manually access an image file, you must know or be able to look up the full filename.
fileName = "Earthshot-EN-Info.png";
if (assets.ContainsKey(FAST.Application.language)) {
    if (assets[currentLanguage].ContainsKey(fileName)) {
        Texture2D texture = assets[currentLanguage][fileName] as Texture2D;
    }
}

// Manually access an audio file, you must know or be able to look up the full filename.
fileName = "Earthshot-EN-Info-Narration.mp3";
if (assets.ContainsKey(FAST.Application.language)) {
    if (assets[currentLanguage].ContainsKey(fileName)) {
        AudioClip audioClip = assets[currentLanguage][fileName] as AudioClip;
    }
}
```

> [!WARNING]
> Manually accessing video files is not useful because they can't be stored as an object, just as a file path `string`. This code is  only for demonstration purposes to understand how video file information is stored, but is not something you would ever do. 

``` csharp
// Manually access a video file, you must know or be able to look up the full filename.
fileName = "Earthshot-EN-Info-Video.mp4";
if (assets.ContainsKey(FAST.Application.language)) {
    if (assets[currentLanguage].ContainsKey(fileName)) {
        // The videoPath is an absolute path to the file
        string videoPath = assets[currentLanguage][fileName] as string;
        VideoPlayer videoPlayer = new() {
            url = videoPath,
            source = VideoSource.Url
        };
    }
}
```

## Access the Serial connections

``` csharp
SerialConnection serialConnectionToAccess;

// Access a serial connection by index
serialConnectionToAccess = FAST.Application.serialConnections[0];

// Find a serial connection by ID
// The ID for each serial connection is specified in the settings file
string idToFind = "Arduino";

// Option 1: Using a foreach loop
foreach (var serialConnection in FAST.Application.serialConnections) {
    if (serialConnection.id.Equals(idToFind)) {
        serialConnectionToAccess = serialConnection;
    }
}

// Option 2: Using LINQ
serialConnectionToAccess = FAST.Application.serialConnections.Single(x => x.id.Equals(idToFind));
```

## Access the UDP connections

``` csharp
UdpConnection udpConnectionToAccess;

// Access a UDP connection by index
udpConnectionToAccess = FAST.Application.udpConnections[0];

// Find a UDP connection by ID
// The ID for each UDP connection is specified in the settings file
string idToFind = "Computer Vision";

// Option 1: Using a foreach loop
foreach (var udpConnection in FAST.Application.udpConnections) {
    if (udpConnection.id.Equals(idToFind)) {
        udpConnectionToAccess = udpConnection;
    }
}

// Option 2: Using LINQ
udpConnectionToAccess = FAST.Application.udpConnections.Single(x => x.id.Equals(idToFind));
```

## Access the web requests

``` csharp
WebRequest webRequestToAccess;

// Access a web request by index
webRequestToAccess = FAST.Application.webRequests[0];

// Find a web request by ID
// The ID for each web request is specified in the settings file
string idToFind = "Web Server";

// Option 1: Using a foreach loop
foreach (var webRequest in FAST.Application.webRequests) {
    if (webRequest.id.Equals(idToFind)) {
        webRequestToAccess = webRequest;
    }
}

// Option 2: Using LINQ
webRequestToAccess = FAST.Application.webRequests.Single(x => x.id.Equals(idToFind));
```

## Other convenience functions

These functions are part of the **Startup Prefab** and are assigned to key presses on the **Application Key Binding** `GameObject`.

``` csharp
// Toggle the mouse cursor on/off
FAST.Application.ToggleCursor();

// Toggle the application fullscreen/windowed
FAST.Application.ToggleFullscreen();

// Quit the application by exiting the Unity Player or Editor play mode
FAST.Application.Quit();
```

## See also

* [Application class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_application.html)