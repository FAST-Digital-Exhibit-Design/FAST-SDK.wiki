The **`UdpConnectionSettings`** is a data structure to store [**`UdpConnection`**](Udp-Connection) 
and [**`UdpConnectionLoader`**](Udp-Connection-Loader) settings.

> [!Note]
> This data structure is used in the activity settings class that derives from [**`BaseSettings`**](Base-Settings).  

## Properties

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Id | A unique name to identify this [**`UdpConnection`**](Udp-Connection). | | X |
| Local Receive Port | The local port to recieve data from for this [**`UdpConnection`**](Udp-Connection). | | X |
| Local Send Port | The local port to send data from for this [**`UdpConnection`**](Udp-Connection). | | X |
| Remote Ip Address | The remote IP address to communicate with for this [**`UdpConnection`**](Udp-Connection). | | X |
| Remote Port | The remote port to send data to for this [**`UdpConnection`**](Udp-Connection). | | X |
| Prefix Error Message | A message that will be added before the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |
| Replacement Error Message | A message that will replace the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |
| Suffix Error Message | A message that will be added after the [**`LoadingProgress`**](Loading-Progress) error message at runtime. | | X |

## Access the UDP connection settings

``` csharp
ActivitySettings activitySettings = FAST.Application.settings;
UdpConnectionSettings udpConnectionSettingsToAccess;

// Access UDP connection settings by index
udpConnectionSettingsToAccess = activitySettings.udpConnectionSettings[0];

// Find UDP connection settings by ID
// The ID for each UDP connection is specified in the settings file
string idToFind = "Computer Vision";

// Option 1: Using a foreach loop
foreach (var udpConnectionSettings in activitySettings.udpConnectionSettings) {
    if (udpConnectionSettings.id.Equals(idToFind)) {
        udpConnectionSettingsToAccess = udpConnectionSettings;
    }
}

// Option 2: Using LINQ
udpConnectionSettingsToAccess = activitySettings.udpConnectionSettings.Single(x => x.id.Equals(idToFind));
```

## Example XML file

This is an example of the **`UdpConnectionSettings`** section of the activity settings.

``` xml
<?xml version="1.0"?>
<ActivitySettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <!-- Other activity settings removed for brevity -->
  <udpConnectionSettings id="Computer Vision">
    <localReceivePort>60000</localReceivePort>
    <localSendPort>60001</localSendPort>
    <remoteIpAddress>127.0.0.1</remoteIpAddress>
    <remotePort>50000</remotePort>
    <prefixErrorMessage />
    <replacementErrorMessage />
    <suffixErrorMessage />
  </udpConnectionSettings>
</ActivitySettings>
```

## See also

* [UdpConnectionSettings class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_udp_connection_settings.html)