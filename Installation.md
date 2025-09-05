## System Requirements

* Microsoft Windows 10 or 11
* Unity Editor 2022.3.0 or later
* [NaughtyAttributes](https://github.com/dbrizov/NaughtyAttributes) Unity package

> [!NOTE]
> Mac support was tested on macOS Sequoia 15.4 with Apple Silicon. Other system 
configurations may work but were not tested.

## Procedure

> [!WARNING]
> If you want to install Unity packages from a Git URL, you must:
> * Install the [Git client](https://git-scm.com/) (minimum version 2.14.0) 
on your computer.
> * On Windows, add the Git executable path to the `PATH` system environment 
variable.

1. Verify Unity's Api Compatibility Level by navigating to Unity's main 
menu and selecting **Edit > Project Settings > Player > Other settings**. 
Under the **Configuration** heading, set **Api Compatibility Level** to 
**.NET Framework**.

2. Open the Package Manager window by navigating to Unity's main menu 
and selecting **Window > Package Manager**.

3. Under the **In Project** list of packages, find and remove **Input System**. 
When prompted, restart the Unity Editor.

4. Navigate to the **Assets** folder in the **Project** window and delete 
`InputSystem_Actions`, if the file exists.

5. Open the Package Manager window again by navigating to Unity's main menu 
and selecting **Window > Package Manager**.

6. Install the NaughtyAttributes package using **Add package from git URL** 
from the Unity Package Manager:

    ```
    https://github.com/dbrizov/NaughtyAttributes.git#upm
    ```

7. Install the FAST SDK package using **Add package from git URL** 
from the Unity Package Manager:

    ```
    https://github.com/FAST-Digital-Exhibit-Design/FAST-SDK.git
    ```

    **OR**
    
    Download the source code `.zip` or `.tar.gz` file from 
    [Releases](https://github.com/FAST-Digital-Exhibit-Design/FAST-SDK/releases) 
    and extract it locally. Then install the FAST SDK package using 
    **Add package from disk** from the Unity Package Manager.

## Support for SDK code comments

The SDK has code comments available to IDEs that parse and display them, 
but they are not displayed by default for Unity packages due to the way 
script assemblies are generated. One workaround suggested by Unity is to 
generate .csproj files by navigating to Unity's main menu and selecting 
**Edit > Preferences > External Tools**. Under the **Generate .csproj files:** 
heading, check the box for **Git packages** or **Local packages** depending 
on how you installed the SDK.

![Screenshot of External Tools settings in Preferences](images/Installation-EnablePackageDocumentation.png)

## Other helpful resources

* [.NET profile support](https://docs.unity3d.com/2022.3/Documentation/Manual/dotnetProfileSupport.html)
* [Install a UPM package from a Git URL](https://docs.unity3d.com/2022.3/Documentation/Manual/upm-ui-giturl.html)
* [Install a UPM package from a local folder](https://docs.unity3d.com/2022.3/Documentation/Manual/upm-ui-local.html)