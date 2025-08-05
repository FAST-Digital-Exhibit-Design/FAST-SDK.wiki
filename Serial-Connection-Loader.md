The **`SerialConnectionLoader`** component verifies and opens a serial port connection on startup.

![Screenshot of SerialConnectionLoader component in Inspector](images/SerialConnectionLoader-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`StartupLoader`**](Startup-Loader)

| Property | Description |
| :--- | :--- |
| Settings Index | The index of the [**`SerialConnectionSettings`**](Serial-Connection-Settings) to use in the activity settings. Set to `-1` if you aren't loading settings from the activity settings and are just using Inspector values.|
| Max Attempts | The number of times the specified COM port will be tried before searching for another connected COM port. Also, the number of times that the COM port found in the search will be tried before failing. |
| Search Method | The search method that will be used if connecting to the specified COM port fails. |
| └ None  | Other ports won't be searched. |
| └ First Available | The search will start on `COM3` and increment by 1 until a connection is made or `COM256` is reached. **This is only available on Windows**. |
| └ First Named  | A lookup table of serial device names and ports will be made. Then the table will be searched for the first device name that matches the specified search name. **This is only available on Windows**. |
| Search Name | The name of the serial device to search for if connecting to the specified COM port fails. This is only available when **Search Method** is set to **First Named**. |

## See also

* [SerialConnectionLoader class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_serial_connection_loader.html)