The **`VideoPlayerFromFile`** is a class to help use a video asset loaded from the 
file system for the current skin in multiple languages. The video asset is 
automatically assigned to a `VideoPlayer` component as a URL.

> [!NOTE]
> This script requires a `VideoPlayer` component, which will be added if one 
doesn't exist on the `GameObject`.

![Screenshot of VideoPlayerFromFile component in Inspector](images/VideoPlayerFromFile-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`AssetFromFile`**](Asset-From-File)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Video Player | The `VideoPlayer` component that the video asset is loaded into. If no `VideoPlayer` is assigned in the Inspector, it will be retrieved at runtime during `Awake()`. | X | |

## Supported video formats

> [!IMPORTANT]
> H.264 is the optimal supported video codec for most platforms. It offers the best cross-platform compatibility, but the Linux Editor doesn’t support this codec. For Linux, the optimal encoding is a .webm container using VP8 for video tracks and Vorbis for audio.

> [!CAUTION]
> H.265 is only supported in Unity if it's already installed on your system. Unity might only support the 'hev1' version of the codec, but not the 'hvc1' version. For Windows, you can [buy Microsoft's HEVC Video Extensions from the Microsoft Store](https://apps.microsoft.com/detail/9nmzlz57r3t7?hl=en-US&gl=US).

| Extension	| Windows |	macOS | Linux |
| :--- | :--- | :--- | :--- |
| .asf	| ✓ | | |
| .avi	| ✓ | | |
| .dv	| ✓ | ✓ | |	
| .m4v	| ✓ | ✓ | |
| .mov	| ✓ | ✓ | |
| .mp4	| ✓ | ✓ | |
| .mpg	| ✓ | ✓ | |
| .mpeg	| ✓ | ✓ | |
| .ogv	| ✓ | ✓ | ✓ |
| .vp8	| ✓ | ✓ | ✓ |
| .webm	| ✓ | ✓ | ✓ |
| .wmv	| ✓ | | |

## See also

* [VideoPlayerFromFile class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_video_player_from_file.html)
* [More info about video files in Unity](https://docs.unity3d.com/Manual/VideoSources-FileCompatibility.html)
* [More info about H.265 support in Unity](https://discussions.unity.com/t/h-265-video-codec-not-quite-supported/803832)