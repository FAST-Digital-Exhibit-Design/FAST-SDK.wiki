The **`UdpConnectionLoader`** component verifies and opens a UDP connection on a startup.

![Screenshot of UdpConnectionLoader component in Inspector](images/UdpConnectionLoader-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`StartupLoader`**](Startup-Loader)

| Property | Description |
| :--- | :--- |
| Settings Index | The index of the [**`UdpConnectionSettings`**](Udp-Connection-Settings) to use in the activity settings. Set to `-1` if you aren't loading settings from the activity settings and are just using Inspector values.|
| Max Attempts | The number of times to try opening the UDP connection before failing. |

## See also

* [UdpConnectionLoader class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_udp_connection_loader.html)