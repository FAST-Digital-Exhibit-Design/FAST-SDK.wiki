The **`AudioClipFromFile`** is a class to help use an audio asset loaded from the 
file system for the current skin in multiple languages.

![Screenshot of AudioClipFromFile component in Inspector](images/AudioClipFromFile-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`AssetFromFile`**](Asset-From-File)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Audio Clip | The `AudioClip` that the audio asset is loaded into. | X | |

## Supported audio formats

> [!IMPORTANT]
> Use constant bitrate (CBR) for MP3 files because Unity doesn't load/play variable bitrate (VBR) MP3 files correctly.

| Format | Extensions |
| :--- | :--- |
| MPEG layer 3 | .mp3 |
| Ogg Vorbis | .ogg |
| Microsoft Wave | .wav |
| Ultimate Soundtracker module | .mod |
| Impulse Tracker module | .it |
| Scream Tracker module | .s3m |
| FastTracker 2 module | .xm |

<!-- TODO: Add support to SDK for: 
| Free Lossless Audio Codec (FLAC) | .flac |
| Audio Interchange File Format | .aiff / .aif | 
Then update documentation.
-->

## Access the audio clip

``` csharp
// Print the name of the audio clip loaded from file
AudioClip audioClip = audioClipFromFile.audioClip;
Debug.Log(audioClip.name);

// An example of the output this code produces:
/*
    Demo-EN-Info-Narration.mp3
*/
```

## See also

* [AudioClipFromFile class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_audio_clip_from_file.html)
* [More info about audio files in Unity](https://docs.unity3d.com/Manual/AudioFiles.html)