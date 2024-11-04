The **`WebRequestSettings`** is a data structure to store [**`WebRequest`**](Web-Request) 
and [**`WebRequestLoader`**](Web-Request-Loader) settings.

> [!Note]
> This data structure is used in the activity settings class that derives from [**`BaseSettings`**](Base-Settings). 

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Id | A unique name to identify this [**`WebRequest`**](Web-Request). | | X |
| Uri | The target URI for the [**`WebRequest`**](Web-Request) to communicate with. | | X |
| Prefix Error Message | A message that will be added before the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |
| Replacement Error Message | A message that will replace the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |
| Suffix Error Message | A message that will be added after the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |

## Access the web request settings

``` csharp
ActivitySettings activitySettings = FAST.Application.settings;
WebRequestSettings webRequestSettingsToAccess;

// Access web request settings by index
webRequestSettingsToAccess = activitySettings.webRequestSettings[0];

// Find web request settings by ID
// The ID for each web request is specified in the settings file
string idToFind = "Web Server";

// Option 1: Using a foreach loop
foreach (var webRequestSettings in activitySettings.webRequestSettings) {
    if (webRequestSettings.id.Equals(idToFind)) {
        webRequestSettingsToAccess = webRequestSettings;
    }
}

// Option 2: Using LINQ
webRequestSettingsToAccess = activitySettings.webRequestSettings.Single(x => x.id.Equals(idToFind));
```

## Example XML file

This is an example of the **`WebRequestSettings`** section of the activity settings.

``` xml
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <!-- Other activity settings removed for brevity -->
  <webRequestSettings id="MOS Server">
    <uri>https://www.mos.org/</uri>
    <prefixErrorMessage />
    <replacementErrorMessage />
    <suffixErrorMessage />
  </webRequestSettings>
</ActivitySettings>
```

## See also

* [WebRequestSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_web_request_settings.html)