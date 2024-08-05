The `AudioSourceFromFile` is a class to help use an audio asset loaded from the 
file system for the current skin in multiple languages. The audio asset is 
automatically assigned to an Audio Source component as a clip.

> [!NOTE]
> This script requires an Audio Source component, which will be added if one 
doesn't exist on the Game Object.

![Screenshot of AudioSourceFromFile component in Inspector](images/AudioSourceFromFile-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [Asset From File](Asset-From-File)

The following properties are automatically filled in at runtime:

| Property | Description |
| :--- | :--- |
| Audio Source | The Audio Source component that the audio asset is loaded into. If no Audio Source is assigned in the Inspector, it will be retrieved at runtime during `Awake()`. |

## See also

* [AudioSourceFromFile class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_audio_source_from_file.html)