The **`AudioPlayer`** component plays `AudioClips` from a playlist, which 
can make it easier to animate a sequence or reuse audio split into separate 
files. Additionally, audio can be played on multiple channels or specific 
channels to control the speaker output.

This component was designed primiarily for narration, but it could be used for 
any type of audio.

> [!NOTE]
> This script requires an `AudioSource` component, which will be added if one 
doesn't exist on the `GameObject`.

![Screenshot of AudioPlayer component in Inspector](images/AudioPlayer-Inspector.png)

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Max Volume | The maximum volume of the `AudioSources` associated with this **`AudioPlayer`**. The volume range is clamped to `[0.0, 1.0]` | | |
| Target Channels | The array to select which channels to use. Set an element to `true` if that index represents a channel to use. | | |
| Is Running | Indicates the **`AudioPlayer`** is running a play or stop command if `true`. | X | |
| Progress | Indicates the amount of the playlist that has been played so far. The progress range is normalized to `[0.0, 1.0]` | X | |
| Is Paused | Indicates the **`AudioPlayer`** playback is paused during a play command. | X | |
| Is Fade Volume On Stop | Set to `true` to fade the volume as the **`AudioPlayer`** stops. | | | 
| Volume Fade Duration | The volume fade duration in seconds when the **`AudioPlayer`** stops if **`AudioPlayer.isFadeVolumeOnStop`** is set to `true`. | | |
| On Clip Start | Calls the function(s) subscribed to this `UnityEvent` when an `AudioClip` starts playing. The `string` parameter passed into the callback function(s) is the name of the `AudioClip` that started playing. | | |
| On Clip Stop | Calls the function(s) subscribed to this `UnityEvent` when an `AudioClip` stops playing before it reaches the end. The `string` parameter passed into the callback function(s) is the name of the `AudioClip` that stopped playing. | | |
| On Clip End | Calls the function(s) subscribed to this `UnityEvent` when an `AudioClip` reaches the end. The `string` parameter passed into the callback function(s) is the name of the `AudioClip` that reached the end. | | |
| Playlist | The list of `AudioClips` that are playing or queued to play when the **`AudioPlayer`** begins playing. This attribute is primarily to make the playlist visible in the Inspector at runtime. Use the **`AudioPlayer`** functions to modify the playlist. | X | |

## Create a playlist

Both methods shown below for creating a playlist are equivalent:

``` csharp
AudioPlayer audioPlayer;
AudioClip[] audioClips;

// Option 1: Create a playlist by adding each audio clip
audioPlayer.ClearPlaylist();
audioPlayer.AddToPlaylist(audioClips[0]);
audioPlayer.AddToPlaylist(audioClips[1]);
audioPlayer.AddToPlaylist(audioClips[2]);

// Option 2: Create a playlist from an array of audio clips
audioPlayer.NewPlaylist(audioClips);
```

## Play a playlist

``` csharp
AudioPlayer audioPlayer;
AudioClip[] audioClips;

// Option 1: Play an existing playlist
audioPlayer.Play();

// Option 2: Create a new playlist from an array of audio clips and play it
audioPlayer.Play(audioClips);
```

## Stop the audio player

``` csharp
AudioPlayer audioPlayer;

// Stoping the audio player won't clear the playlist
audioPlayer.Stop();
```

## Add a pause clip to a playlist

Sometimes, you may need to insert a pause or empty audio clip into the playlist. 
Use the **`AudioClipExtensions`**(Audio-Clip-Extensions) for this:

``` csharp
AudioPlayer audioPlayer;
float pauseSeconds = 5.0f;

// Create a 5 second pause clip and add it to the playlist
audioPlayer.AddToPlaylist(AudioClipExtensions.CreatePauseClip(pauseSeconds));
```

## Add a multi-channel audio clip to a playlist

Sometimes, you may need to add an audio clip that plays through specific 
channels into the playlist. Use the **`AudioClipExtensions`**(Audio-Clip-Extensions) 
for this:

``` csharp
AudioPlayer audioPlayer;
AudioClip[] audioClips;
bool[] channels = new[] { false, true };

// Create a multi-channel clip that plays through channel 2, but not channel 1, 
// and add it to the playlist
audioPlayer.AddToPlaylist(audioClips[0].CreateChannelClip(channels));
```

## See also

* [AudioPlayer class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_audio_player.html)