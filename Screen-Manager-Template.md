The **`ScreenManagerTemplate`** is a "template" base class used to manage 
screen states, respond to interaction, change the screen, or change the 
language. Inherit from this class to define a screen manager class with 
modified or additional functionality specific to your activity.

> [!WARNING]
> You must create your own base screen class that derives from **`ScreenTemplate`** 
before you can create a screen manager class that derives from **`ScreenManagerTemplate`**. 

Derive from this "template" base class to create a screen manager.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

public class CustomScreenManager : ScreenManagerTemplate<CustomBaseScreen>
{
  // Add custom functions and properties
}
```

![Screenshot of ScreenTemplate component in Inspector](images/ScreenManagerTemplate-Inspector.png)

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Audio Player | A reference to a [**`AudioPlayer`**](Audio-Player) that will be used for playback of sequential audio that isn't specific to any screen. | | |
| Current Screen Name | The name of the current, active screen state. | | |
| Screens List | A list of all the screen states as **`ScreenTemplates`**. | | |

<!-- TODO: Consider making this just a link in "See also section" --->
## Creating a screen manager example

This is an abbreviated example **ActivityScreenManager.cs** file from the 
**FAST Object Investigation** template.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.Events;
using UnityEngine.EventSystems;
using UnityEngine.UI;
using FAST;

public class ActivityScreenManager : ScreenManagerTemplate<ActivityScreen>
{
    [Header("Object Exploration Settings")]
    [SerializeField]
    private string previousScreenName;
    [SerializeField]
    private ScannerManager objectScanner;

    private const int maxNumObjects = 8;
    public int numTeasers;
    public int teaserIndex;
    public string teaserName;

    public bool isShowSummary = true;
    public int numGuesses;
    [SerializeField]
    private int maxNumGuesses;
    public int scannedIndex; // scanned object
    public int selectedIndex; // selected object

    public UnityEvent<bool> ChangeScanAudio;

    override protected void Start()
    {
        ActivitySettings settings = FAST.Application.settings;
        numTeasers = settings.objectSettings.objectData.Length;
        if (numTeasers > maxNumObjects) {
            string logTitle = "Too many objects defined!";
            string logMessage = $"Only the first {maxNumObjects} of {numTeasers} objects listed in the object settings can be used. " +
                "This restriction is a hard-coded limitation, which requires software modifications to be changed.\n"+
                $"The object settings file can be found within the {FAST.Application.skin} folder where this application is installed: " +
                $"\n\t{FAST.Application.activityDirectory}\n\t\tAssets\n\t\t\t{FAST.Application.skin}\n\t\t\t*-Object-settings.xml";
            Debug.LogWarning($"WARNING\n{logTitle}\n{logMessage}\n");
            numTeasers = maxNumObjects;
        }
        maxNumGuesses = settings.objectSettings.maxNumGuesses;

        teaserIndex = -1;
        teaserName = "None";
        scannedIndex = 0;
        selectedIndex = 0;

        base.Start();
    }

    public void OnRepeatNarration()
    {
        screens[currentScreenName].PlayScreen();
    }

    public void OnObjectChanged(int index)
    {
        bool isScan = true;
        if (currentScreenName.Equals("reward") || currentScreenName.Equals("summary")) {
            isScan = false;
        }

        objectScanner.OnObjectChanged(index, isScan);
    }

    public void OnScanStart()
    {
        screens[currentScreenName].OnScanStart();
    }

    public void OnScanDone(int index)
    {
        scannedIndex = index;

        if (currentScreenName.Equals("start")) {
            if (scannedIndex.Equals(0)) {
                ChangeScreen("teaser");
            }
        }
        else if (scannedIndex > 0) {
            selectedIndex = scannedIndex;
            numGuesses++;

            if (selectedIndex == (teaserIndex + 1)) {
                ChangeScreen("reward");
            }
            else {
                if (numGuesses >= maxNumGuesses) {
                    ChangeScreen("skip");
                }
                else {
                    ChangeScreen("hint");
                }
            }
        }

        screens[currentScreenName].OnScanDone();
    }

    override public void ChangeScreen(string newScreenName)
    {
        if (newScreenName.Equals("start") && scannedIndex.Equals(0)) {
            newScreenName = "teaser";
        }

        if (newScreenName.Equals("teaser")) {
            selectedIndex = scannedIndex;
            numGuesses = 0;
            isShowSummary = true;
            teaserIndex = ++teaserIndex % numTeasers;
            ActivitySettings settings = FAST.Application.settings;
            teaserName = settings.objectSettings.objectData[teaserIndex].name;
        }

        if (currentScreenName != null && screens.ContainsKey(currentScreenName)) {
            screens[currentScreenName].gameObject.SetActive(false);
        }

        currentScreenName = newScreenName;
        if (currentScreenName != null && screens.ContainsKey(currentScreenName)) {
            screens[currentScreenName].gameObject.SetActive(true);
        }


        ChangeScanAudio.Invoke(currentScreenName.Equals("teaser"));
    }
    protected override IEnumerator ChangeLanguage()
    {
        if (currentScreenName != null && screens.ContainsKey(currentScreenName)) {
            screens[currentScreenName].gameObject.SetActive(false);
        }
        FAST.Application.ChangeLanguage(FAST.Application.ChangeLanguageMode.Next);

        if (!currentScreenName.Equals("language")) {
            previousScreenName = currentScreenName;
        }
        currentScreenName = "language";

        ActivityScreen languageScreen = screens["language"];
        languageScreen.gameObject.SetActive(true);
        yield return new WaitWhile(() => languageScreen.IsPlaying);
        languageScreen.gameObject.SetActive(false);

        currentScreenName = previousScreenName;
        if (currentScreenName != null && screens.ContainsKey(currentScreenName)) {
            screens[currentScreenName].gameObject.SetActive(true);
        }
    }
}
```

## See also

* [ScreenTemplate class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_screen_manager_template.html)