The **`ImagePlayer`** component plays an image sequence of `Sprites` similar 
to a GIF. The current image frame is rendered to the UI as an `Image`.

This component was designed primiarily for narration, but it could be used for 
any type of audio.

> [!NOTE]
> This script requires an `Image` component, which will be added if one 
doesn't exist on the `GameObject`.

![Screenshot of ImagePlayer component in Inspector](images/ImagePlayer-Inspector.png)

## Properties

| Property | Description |
| :--- | :--- |
| Ui Image | The `Image` component that the current image frame is loaded into. If no `Image` is assigned in the Inspector, it will be retrieved at runtime during `Awake()`. |
| Frame Rate | The framerate that the image sequence will be played at, measured in frames per second (fps). The minimum framerate is 0.1fps. |
| Play On Awake | Set to `true` if the image sequence should start playing on `Awake()` or `OnEnable()`. |
| Hold Last Frame | Set to `true` if the last frame should be held when the image sequence finishes playing. Otherwise the `Image.color` will be set to clear/transparent. |
| Loop Playback | Set to `true` if the image sequence should play in a loop, otherwise it is played once. |
| Skip On Drop | Set to `true` if frames should be skipped to catch up with the current time. Skipping frames will maintain the duration of the image sequence. |


The following properties are automatically filled in at runtime:

| Property | Description |
| :--- | :--- |
| Current Frame | The index of the current frame being played. |
| Frame Count | The total number of frames in the image sequence. |
| Frame Time | The duration of one frame of the image sequence in seconds. Depends on the **`ImagePlayer.frameRate`**. |
| Current Time | The elapsed play time of the image sequence in seconds. |
| Total Time | The duration of the image sequence in seconds. Depends on the **`ImagePlayer.frameCount`** and **`ImagePlayer.frameTime`**. |
| Is Playing | Indicates the image squence is playing if `true`. |
| Is Paused | Indicates the image squence is paused if `true`. |
| Sprites | The `Sprites` that the image sequence is loaded into. Use **`ImagePlayerFromFile`** to load these `Sprites` at automatically runtime. |


## See also

* [ImagePlayer class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_image_player.html)