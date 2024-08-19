The **`ScreenTemplate`** is a "template" class representing a screen state 
that can be animated to show or hide itself. Inherit from this class to 
define your own base screen class with modified or additional functionality 
specific to your activity. Then, inherit from that base screen class to 
define each screen in the activity and the specifics needed to animate it.

> [!WARNING]
> You must create your own base screen class that derives from **`ScreenTemplate`**. 

Derive from this "template" class to create your base screen class.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

public abstract class BaseScreen : ScreenTemplate
{
    // Add custom functions and properties to your base screen class 
    // that all screen type classes should have.
}
```

Then derive from your base screen class to create custom screen type classes.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

public class CustomScreen : BaseScreen
{
    // Add custom functionality and properties to your specific screen 
    // type class

    protected override IEnumerator PlayScreenAnimation()
    {
        // Add custom animation that is specific to this screen type

        yield return null;
    }
}
```

![Screenshot of ScreenTemplate component in Inspector](images/ScreenTemplate-Inspector.png)

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Is Playing | Returns `true` when the screen is playing its animation. | | |
| Audio Player | A reference to a [**`AudioPlayer`**](Audio-Player) that will be used for playback of sequential audio. | | |

<!-- TODO: Consider making this just a link in "See also section" --->
## Creating a screen example

### 1. Create a base screen class:

This is an abbreviated example **ActivityScreen.cs** file from the 
**FAST Object Investigation** template.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.Events;
using UnityEngine.EventSystems;
using FAST;

public abstract class ActivityScreen : ScreenTemplate
{
    [SerializeField]
    protected ActivityScreenManager screenManager;
    virtual public void OnScanStart() { }
    virtual public void OnScanDone() { }
}
```

### 2. Create a screen type class:

This is an abbreviated example **RewardScreen.cs** file from the 
**FAST Object Investigation** template. Other screen type classes in 
this template include **`StartScreen`**, **`TeaserScreen`**, **`HintScreen`**, 
**`SkipScreen`**, **`SummaryScreen`**, and **`LanguageScreen`**. 

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using UnityEngine.Video;
using FAST;

public class RewardScreen : ActivityScreen
{
    [Header("Video")]
    [SerializeField]
    private VideoPlayer videoPlayer;
    [SerializeField]
    private VideoPlayerFromFile videoPlayerFromFile;
    [SerializeField]
    private RawImage videoImage;

    override protected IEnumerator PlayScreenAnimation()
    {
        // Load and initialize
        videoImage.CrossFadeAlpha(0f, 0f, false);

        videoPlayerFromFile.baseFileName = string.Format("Reward-Video-{0}.mp4", screenManager.teaserName);
        videoPlayerFromFile.Load(FAST.Application.language);
        videoPlayer.Prepare();

        // Animate
        yield return null;
        audioPlayer.Play(new AudioClip[] { audioLUT["Reward-Correct-SoundEffect.mp3"].audioClip });

        yield return new WaitWhile(() => audioPlayer.IsRunning);
        yield return new WaitUntil(() => videoPlayer.isPrepared);
        videoPlayer.Play();

        yield return new WaitForSecondsRealtime(0.1f);
        videoImage.CrossFadeAlpha(1f, 0.5f, false);

        yield return new WaitWhile(() => videoPlayer.isPlaying);


        if (screenManager.isShowSummary) {
            screenManager.ChangeScreen("summary");
        }
        else {
            screenManager.ChangeScreen("start");
        }
    }
}
```

## See also

* [ScreenTemplate class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_screen_template.html)