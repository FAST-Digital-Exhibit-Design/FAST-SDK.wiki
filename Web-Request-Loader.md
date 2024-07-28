The `WebRequestLoader` component verifies and opens a web server connection on startup.

![Screenshot of WebRequestLoader component in Inspector](images/WebRequestLoader-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [Startup Loader](Startup-Loader)

| Property | Description |
| :--- | :--- |
| Settings Index | The index of the `WebRequestSettings` to use in the activity settings. Set to `-1` if you aren't loading settings from the activity settings and are just using Inspector values.|
| Max Attempts | The number of times to try connecting to the web server before failing. |

The following properties are loaded from settings, if they are defined, otherwise the Inspector values are used:

| Property | Description |
| :--- | :--- |
| Id | A unique name to identify this `WebRequest`. |
| Uri | The target URI for the `WebRequest` to communicate with. |


## See also

* [WebRequestLoader class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_web_request_loader.htmll)