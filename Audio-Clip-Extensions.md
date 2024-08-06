The **`AudioClipExtensions`** class extends the functionality of an `AudioClip` 
so it can be converted to a multi-channel `AudioClip`. It also provides a 
helper function to create a pause `AudioClip` that is just empty/silent 
for a specified duration.


## Functions

| Functions | Description |
| :--- | :--- |
| CreateChannelClip() | Create a new multi-channel `AudioClip` from the current `AudioClip`. The new clip can have audio on specifc channels so that it plays through specific speaker(s). |
| CreatePauseClip() | Create an empty `AudioClip`, which could be use for pausing before or after playing another `AudioClip`. |

## Creating a multi-channel clip

> [!WARNING]
> Only the first channel of the original `AudioClip` is used to fill the new 
> multi-channel `AudioClip`.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

public class AudioDemo : MonoBehaviour
{
    [SerializeField]
    AudioPlayer audioPlayer;
    [SerializeField]
    AudioClipFromFile[] runtimeAudioClips;

    public void MultiChannelClipExample()
    {
        bool[] channels = new[] { false, true };

        // Convert the audio clips loaded from file to multi-channel clips that
        // play through channel 2, but not channel 1.
        AudioClip[] multiChannelClips = new[] {
            runtimeAudioClips[0].audioClip.CreateChannelClip(channels),
            runtimeAudioClips[1].audioClip.CreateChannelClip(channels),
        };

        // Create a playlist that will play two audio multi-channel clips.
        audioPlayer.NewPlaylist(new[] {
            multiChannelClips[0],
            multiChannelClips[1]
         });

        // Play the playlist through the audio player.
        audioPlayer.Play();
    }
}
```

## Creating a pause clip

> [!IMPORTANT]
> Creating a pause clip requires accessing the **`AudioClipExtensions`** instead of `AudioClip`.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

public class AudioDemo : MonoBehaviour
{
    [SerializeField]
    AudioPlayer audioPlayer;
    [SerializeField]
    AudioClipFromFile[] runtimeAudioClips;

    public void PauseClipExample()
    {
        // Create a 1 second pause clip
        AudioClip pauseClip = AudioClipExtensions.CreatePauseClip(1f);

        // Create a playlist that will play two audio clips with a 1 second pause between them.
        audioPlayer.NewPlaylist(new[] { 
            runtimeAudioClips[0].audioClip,
            pauseClip,
            runtimeAudioClips[1].audioClip
         });

        // Play the playlist through the audio player
        audioPlayer.Play();
    }
}
```

## See also

* [AudioClipExtensions class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_audio_clip-extensions.html)