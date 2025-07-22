The **`WebRequest`** class provides provides the same functionality as 
`UnityWebRequest`, but adds a string attribute to identify this instance. It 
acts as a wrapper that uses [**`WebRequestLoader`**](Web-Request-Loader) to 
verify and open a web server connection on startup.

For full documentation of `UnityWebRequest`, please see:
* [UnityWebRequest Unity manual reference](https://docs.unity3d.com/2022.3/Documentation/Manual/UnityWebRequest.html)
* [UnityWebRequest scripting API reference](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Networking.UnityWebRequest.html)

## Properties

Properties loaded from settings use [**`WebRequestSettings`**](Web-Request-Settings), if they 
are defined. Otherwise the Inspector values are used.

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Id | Identifies this instance. | | X |

## See also

* [WebRequest class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_web_request.html)
* [UnityWebRequest Unity manual reference](https://docs.unity3d.com/2022.3/Documentation/Manual/UnityWebRequest.html)
* [UnityWebRequest scripting API reference](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Networking.UnityWebRequest.html)