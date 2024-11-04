The **`LogSettings`** is a data structure to store logging settings.

> [!Note]
> This data structure is used in the activity settings class that derives from [**`BaseSettings`**](Base-Settings). 

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Is Logging | Set to `true` if the previous Unity Player log should be saved to [**`InstallationLoader`**](Installation-Loader)**`.logsDirectory`** on startup. | | X |
| Number Of Logs | The number of logs to save before overwriting the oldest one. | | X |

## Access the log settings

``` csharp
ActivitySettings activitySettings = FAST.Application.settings;
LogSettings logSettings = activitySettings.logSettings;
```

## Example XML file

This is an example of the **`LogSettings`** section of the activity settings.

``` xml
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <!-- Other activity settings removed for brevity -->
  <logSettings>
    <isLogging>true</isLogging>
    <numberOfLogs>10</numberOfLogs>
  </logSettings>
</ActivitySettings>
```

## See also

* [LogSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_log_settings.html)