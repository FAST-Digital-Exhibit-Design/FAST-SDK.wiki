The `VideoPlayerFromFile` is a class to help use a video asset loaded from the 
file system for the current skin in multiple languages. The video asset is 
automatically assigned to a Video Player component as a URL.

> [!NOTE]
> This script requires a Video Player component, which will be added if one 
doesn't exist on the Game Object.

![Screenshot of VideoPlayerFromFile component in Inspector](images/VideoPlayerFromFile-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [Asset From File](Asset-From-File)

The following properties are automatically filled in at runtime:

| Property | Description |
| :--- | :--- |
| Video Player | The Video Player component that the video asset is loaded into. If no Video Player is assigned in the Inspector, it will be retrieved at runtime during `Awake()`. |

## See also

* [VideoPlayerFromFile class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_video_player_from_file.html)