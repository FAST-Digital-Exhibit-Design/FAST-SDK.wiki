## Activity

An activity is shorthand for the digital exhibit experience.

* The activity scene is the Unity scene where the digital exhibit experience is primarily defined. 
* The activity software is the executable that results from building the Unity project.
* The activity directory is the root folder that contains all the files and folders needed to run the executable.
* Etc.

## Assets

Assets are the media files that are loaded from the file system at runtime. These could be images, videos, or audio. 
**These aren't the Assets in your Unity project.**

## Content Skin

A content skin is a named collection of *assets* about a specific content topic. Each content skin is like a themed 
version of the activity.

## Template

A template implements an activity in a way that is content agnostic and is skinnable. It loads a content skin at runtime.

## Languages

Each content skin can be translated into multiple languages and those languages are loaded at runtime.

## Settings

Settings are defined in XML files and can be used to specify what content skin to use, what languages to load, 
what IO connections should be made, etc. Most settings are defined per content skin, since each skin is a 
variation of the underlying activity.

## Multiple Unity Scenes

You must have two scene files when using the SDK. One scene file for handling startup to load dependencies and report 
progress or errors. And another scene for running the activity. When startup is successful, the activity scene is 
**additively** loaded because the startup scene will have the GameObjects needed for UDP connections, serial connections, 
and other dependencies that you will want to access.

When a Unity application starts, the first thing it will do is load the default scene, which is `scene[0]` in the Unity Editor **Build Settings** window. So, `scene[0]` should be set at the startup scene and `scene[1]` should be set as the activity scene.