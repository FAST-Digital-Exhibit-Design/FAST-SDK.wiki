Every FAST application has the same basic file structure. The following example is from the FAST Object Investigation 
template:

```
FAST-Object-Investigation
│   config.xml
│   
├───Application
│       FAST-Object-Investigation.exe
│                       
├───Assets
│   └───Geology
│       │   Geology-settings.xml
│       │   
│       ├───EN         
│       ├───ES
│       └───Shared
│       
└───Logs
```
| File or Directory | Description | Notes |
| :--- | :--- | :--- |
| FAST-Object-Investigation | The activity directory, it is the root of the file structure. | This directory is required, but the name can be customized. |
| config.xml | The XML file where the content skin to use is specified. | This file is required. |
| Application | The application directory, it is where the Unity build files should be stored. | This directory is required. |
| FAST-Object-Investigation.exe | The executable that results from the Unity build. | This file is required, but the name can be customized |
| Assets | The assets directory where all the media assets for are stored. | This directory is required. |
| Geology | The content skin directory where all the media assets for the Geology skin are stored. | At least one (1) skin directory is required. |
| Geology-settings.xml | The XML file where the activity settings for the Geology skin are specified. | This file is required and must match the format of *skinName*-settings.xml |
| EN | The assets directory where all the English language Geology skin media assets for are stored. | At least one (1) language directory is required per skin. |
| ES | The assets directory where all the Spanish language Geology skin media assets for are stored. | At least one (1) language directory is required per skin. |
| Shared | The assets directory where Geology skin media assets that can be shared by all languages (language agnostic) are stored. | This directory is optional. |
| Logs | The logs directory where the previous Unity log is saved on startup. Logging can be turned off in the activity settings for each skin. | This directory is required. |