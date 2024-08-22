The **`SerialConnection`** component provides methods to communicate over 
a serial port. Receiving data is threaded for high-performance.

> [!IMPORTANT]
> This class is designed to communicate over serial using `string` messages, not `bytes`.

![Screenshot of SerialConnection component in Inspector](images/SerialConnection-Inspector.png)

## Properties

Properties loaded from settings use [**`SerialConnectionSettings`**](Serial-Connection-Settings), if they 
are defined. Otherwise the Inspector values are used.

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Id | Identifies this instance. | | X |
| Com Port | The COM port to use for serial communication. | | X |
| Baud Rate | The baud rate to use for serial communication. | | X |
| Read Timeout | The number of milliseconds before a time-out occurs when a read operation does not finish. | | |
| Wite Timeout | The number of milliseconds before a time-out occurs when a write operation does not finish. | | |
| Is Overwite | Set to `true` if the incoming data should overwrite the previous data. Otherwise the data will added to **`SerialConnection.Data`** in the order it is recieved. | | |
| Is Logging | Set to `true` if all serial activity should be logged to the Editor Console or Player log. Recieved messages are not logged because the communication may be too frequent. | | |


## See also

* [SerialConnection class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_serial_connection.html)