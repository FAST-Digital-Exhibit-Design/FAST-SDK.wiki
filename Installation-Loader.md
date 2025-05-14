The **`InstallationLoader`** component verifies the file and folder structure 
where this activity is installed.

![Screenshot of InstallationLoader component in Inspector](images/InstallationLoader-Inspector.png)

## Properties

> [!CAUTION]
> If you don't set the **Editor Install Directory** correctly, the startup process 
> will fail in the Editor with errors about not being able to find files and folders.

> [!NOTE]
> Properties not listed here are inherited from [**`StartupLoader`**](Startup-Loader)

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Editor Install Directory | The directory with the activity file structure to use while developing in the Unity Editor. The path can be absolute or relative to the Unity project folder and can include Environment variables. | | |
| Activity Directory | The path to the root folder where this activity is installed. | X | |
| Application Directory | The path to the Application folder where this activity is installed. | X | |
| Assets Directory | The path to the Assets folder where this activity is installed. | X | |
| Logs Directory | The path to the Logs folder where this activity is installed. | X | |

## Setting the Editor Install Directory

![Screenshot of Editor Install Directory right-click menu in Inspector](images/InstallationLoader-EditorInstallDirectory.png)

When using the Unity Editor, an activity install directory must be provided 
because the **`InstallationLoader`** tries to automatically determine all activity file directories. 
At runtime, `System.IO.Directory.GetCurrentDirectory()` can be used to get the directory where 
the executable is running from. But from Play mode in the Editor, that current 
directory is the root of the current Unity project. That's probably not where you've 
installed the file structure for your activity, so instead the **Editor Install Directory** 
is used.

To assign the **Editor Install Directory**, right-click on the property 
name. Then choose either **Select Directory as Relative Path** or 
**Select Directory as Absolute Path** to open a File Explorer window that 
lets you select a folder to use.

You might want to use a relative path if you want to store your activity 
files in your Unity project. For example, in a **Build** folder in the 
root of your Unity project. The relative path will still work if you send 
your Unity project to someone else. On the other hand, you might want to 
use an absolute path if you want to store your activity files outside of 
your Unity project, in a place that isn't user specific. For example, in 
**C:/Exhibits/ProjectName/ActivityName** or something similar.

To use an Environment variable, replace the part of the path represented by 
the Environment variable with its name surronded by **%** symbols. For example, 
**%OneDrive%\Builds\FAST\ObjectInvestigation\v1** or something similar.

## Access installation folder names

``` csharp
// Print the installation folder names
Debug.Log(InstallationLoader.kApplicationFolder);
Debug.Log(InstallationLoader.kAssetsFolder);
Debug.Log(InstallationLoader.kLogsFolder);

// An example of the output this code produces:
/*
    Application
    Assets
    Logs
*/
```

## See also

* [InstallationLoader class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_installation_loader.html)