The **`UdpConnection`** component provides methods to communicate over User 
Datagram Protocol (UDP). Receiving data is threaded for high-performance.

![Screenshot of UdpConnection component in Inspector](images/UdpConnection-Inspector.png)

## Properties

Properties loaded from settings use [**`UdpConnectionSettings`**](Udp-Connection-Settings), if they 
are defined. Otherwise the Inspector values are used.

| Property | Description | Assigned at runtime | Assigned from settings |
| :--- | :--- | :--- | :--- |
| Id | Identifies this instance. | | X |
| Local Receive Port | The port of the local computer to recieve data on. | | X |
| Is Overwite | Set to `true` if the incoming datagram should overwrite the previous datagram. Otherwise the datagram will added to **`UdpConnection.Data`** in the order it is recieved. | | |
| Local Send Port | The port of the local computer to send data from. | | X |
| Is Enable Broadcast | Set to `true` if UDP messages should be broadcast to a subnet. This functions the same as `UdpClient.EnableBroadcast`. | | |
| Remote Ip Address | The IP address of the remote computer to communicate with. | | X |
| Remote Port | The port of the remote computer to send data to. | | X |
| Is Logging | Set to `true` if all UDP activity should be logged to the Editor Console or Player log. Recieved messages are not logged because the communication may be too frequent. | | |


## See also

* [UdpConnection class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_udp_connection.html)