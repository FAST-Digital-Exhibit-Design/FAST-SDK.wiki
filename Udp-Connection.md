The **`UdpConnection`** component provides methods to communicate over User 
Datagram Protocol (UDP). Receiving data is threaded for high-performance.

> [!IMPORTANT]
> This class is designed to communicate over UDP using `bytes`.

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

## Access a UDP connection

``` csharp
UdpConnection udpConnectionToAccess;

// Access a UDP connection by index
udpConnectionToAccess = FAST.Application.udpConnections[0];

// Find a UDP connection by ID
// The ID for each UDP connection is specified in the settings file
string idToFind = "Computer Vision";

// Option 1: Using a foreach loop
foreach (var udpConnection in FAST.Application.udpConnections) {
    if (udpConnection.id.Equals(idToFind)) {
        udpConnectionToAccess = udpConnection;
    }
}

// Option 2: Using LINQ
udpConnectionToAccess = FAST.Application.udpConnections.Single(x => x.id.Equals(idToFind));
```

## Read `byte[]` data

You can poll the UDP data and read it as a `string`:

``` csharp
// Read all the current data as a string
List<byte[]> data = udpConnection.Data;

if (data != null && data.Count > 0) {
    // First datagram as a string
    Debug.Log(System.Text.Encoding.Default.GetString(data[0]));

    // Last datagram as a string
    Debug.Log(System.Text.Encoding.Default.GetString(data[^1]));

    // All datagrams as a string
    foreach (byte[] datagram in data) {
        Debug.Log(System.Text.Encoding.Default.GetString(datagram, 0));
    }
}

// An example of the output this code produces:
/*
    Message 1

    Message 3

    Message 1
    Message 2
    Message 3
*/
```
Or, read it as a `float`:

``` csharp
// Read all the current data as a float
// Assume byte[] length is 4 for the purpose of this example 
List<byte[]> data = udpConnection.Data;

if (data != null && data.Count > 0) {
    // First datagram as a float
    Debug.Log(BitConverter.ToSingle(data[0]));

    // Last datagram as a float
    Debug.Log(BitConverter.ToSingle(data[^1]));

    // All datagrams as floats
    foreach (byte[] datagram in data) {
        Debug.Log(BitConverter.ToSingle(datagram, 0););
    }
}

// An example of the output this code produces:
/*
    1.0

    3.0

    1.0
    2.0
    3.0
*/
```

Or, you can can subscribe to an event (`UnityAction`) that calls functions when data is received:

> [!CAUTION]
> Communication might be frequent because **`UdpConnection`** receives data on a separate thread, but these callbacks execute on Unity's main thread. Use **`UdpConnection.isOverwrite`** to only invoke this event on the most recent data received.

``` csharp
// Call an anonymous function when data is received
udpConnection.onDataReceivedEvent += (datagram) => {
    Debug.Log("Anonymous callback function");
    Debug.Log(System.Text.Encoding.Default.GetString(datagram, 0));
};

// Or, call a named function when data is received
udpConnection.onDataReceivedEvent += CallbackFunction;

static void CallbackFunction(byte[] datagram)
{
    Debug.Log("Named callback function");
    Debug.Log(System.Text.Encoding.Default.GetString(datagram, 0));
}

// An example of the output this code produces when 3 datagrams are received:
/*
    Anonymous callback function
    Message 1
    Named callback function
    Message 1
    
    Anonymous callback function
    Message 2
    Named callback function
    Message 2

    Anonymous callback function
    Message 3
    Named callback function
    Message 3
*/
```

## Send `byte[]` data

``` csharp
// Send string as a byte[]
udpConnection.Send(System.Text.Encoding.Default.GetBytes("Message 1."));

// Send float as a byte[]
udpConnection.Send(BitConverter.GetBytes(2.0f));

// An example of the formatting this code produces:
/*
    Message 1.

    2.0
*/
```

## Manually configure a UDP connection

> [!NOTE]
> A corresponding **`UdpConnectionLoader`** will configure a **`UdpConnection`** using values in the settings or the Inspector on startup.

``` csharp
// Configure the UdpConnection and network attributes
udpConnection.id = "Computer Vision";
udpConnection.localReceivePort = 60000;
udpConnection.localSendPort = 60001;
udpConnection.remoteIpAddress = "0.0.0.0";
udpConnection.remotePort = 50000;
udpConnection.isLogging = false;
```

## Manually open a serial connection

> [!NOTE]
> A corresponding **`UdpConnectionLoader`** will open a **`UdpConnection`** on startup.

``` csharp
// Open the UDP ports associated with this UdpConnection
udpConnection.Open();
```

## See also

* [UdpConnection class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_udp_connection.html)