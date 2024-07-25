# Key Concepts

### Activity

An activity is shorthand for the digital exhibit experience.

* The activity scene is the Unity scene where the digital exhibit experience is primarily defined. 
* The activity software is the executable that results from building the Unity project.
* The activity directory is the root folder that contains all the files and folders needed to run the executable.
* Etc.

### Assets

Assets are the media files that are loaded from the file system at runtime. These could be images, videos, or audio. 
**These aren't the Assets in your Unity project.**

### Content Skin

A content skin is a named collection of *assets* about a specific content topic. Each content skin is like a themed 
version of the activity.

### Template

A template implements an activity in a way that is content agnostic and is skinnable. It loads a content skin at runtime.

### Languages

Each content skin can be translated into multiple languages and those languages are loaded at runtime.

### Settings

Settings are defined in XML files and can be used to specify what content skin to use, what languages to load, 
what IO connections should be made, etc. Most settings are defined per content skin, since each skin is a 
variation of the underlying activity.

### Multiple Unity Scenes

You must have two scene files when using the SDK. One scene file for handling startup to load dependencies and report 
progress or errors. And another scene for running the activity. When startup is successful, the activity scene is 
**additively** loaded because the startup scene will have the GameObjects needed for UDP connections, serial connections, 
and other dependencies that you will want to access.

When a Unity application starts, the first thing it will do is load the default scene, which is `scene[0]` in the Unity Editor **Build Settings** window. So, `scene[0]` should be set at the startup scene and `scene[1]` should be set as the activity scene.

# File Structure

Every FAST application has the same basic file structure. The following example is from the FAST Object Investigation 
template:

```
FAST-Object-Investigation
│   config.xml
│   
├───Application
│       FAST-Object-Investigation.exe
│                       
├───Assets
│   └───Geology
│       │   Geology-settings.xml
│       │   
│       ├───EN         
│       ├───ES
│       └───Shared
│       
└───Logs
```
| File or Directory | Description | Notes |
| :--- | :--- | :--- |
| FAST-Object-Investigation | The activity directory, it is the root of the file structure. | This directory is required, but the name can be customized. |
| config.xml | The XML file where the content skin to use is specified. | This file is required. |
| Application | The application directory, it is where the Unity build files should be stored. | This directory is required. |
| FAST-Object-Investigation.exe | The executable that results from the Unity build. | This file is required, but the name can be customized |
| Assets | The assets directory where all the media assets for are stored. | This directory is required. |
| Geology | The content skin directory where all the media assets for the Geology skin are stored. | At least one (1) skin directory is required. |
| Geology-settings.xml | The XML file where the activity settings for the Geology skin are specified. | This file is required and must match the format of *skinName*-settings.xml |
| EN | The assets directory where all the English language Geology skin media assets for are stored. | At least one (1) language directory is required per skin. |
| ES | The assets directory where all the Spanish language Geology skin media assets for are stored. | At least one (1) language directory is required per skin. |
| Shared | The assets directory where Geology skin media assets that can be shared by all languages (language agnostic) are stored. | This directory is optional. |
| Logs | The logs directory where the previous Unity log is saved on startup. Logging can be turned off in the activity settings for each skin. | This directory is required. |


# Startup Process

Most of the key concepts for developing with the FAST SDK are demonstrated in the startup process. 

> [!NOTE]
> After loading the activity settings, the order of loading other dependencies is flexible.

1. Load the startup scene

    * The startup scene must be set to `scene[0]` so Unity will load it first by default.

2. Load the primary directory paths in the FAST file structure
    
    * Activity directory path
    * Application directory path
    * Assets directory path
    * Logs directory path

3. Load the activity settings

    * The `config.xml` is loaded to read the content skin name.
    * The `skinName-settings.xml` is loaded to read the activity settings.

4. Verify the number of displays connected

    * The number of displays required to run the activity is specified in the activity settings.

5. Load the content skin assets

    * The languages to load are specified in the activity settings.

6. Verify IO connections

    * The IO connections could be serial, UDP, or web request connections and are specified in the activity settings.

7. Load custom dependencies

    * The could startup dependencies with your own custom loading scripts or settings.

8. Load the activity scene

    * The activity scene must be set to `scene[1]` so the SDK will additively load it to begin the activity.