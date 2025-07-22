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

## Access a serial connection

``` csharp
SerialConnection serialConnectionToAccess;

// Access a serial connection by index
serialConnectionToAccess = FAST.Application.serialConnections[0];

// Find a serial connection by ID
// The ID for each serial connection is specified in the settings file
string idToFind = "Arduino";

// Option 1: Using a foreach loop
foreach (var serialConnection in FAST.Application.serialConnections) {
    if (serialConnection.id.Equals(idToFind)) {
        serialConnectionToAccess = serialConnection;
    }
}

// Option 2: Using LINQ
serialConnectionToAccess = FAST.Application.serialConnections.Single(x => x.id.Equals(idToFind));
```

## Read `string` data

You can poll the serial data:

``` csharp
// Read all the current data
List<string> data = serialConnection.Data;

if (data != null && data.Count > 0) {
    // First message
    Debug.Log(data[0]);

    // Last message
    Debug.Log(data[^1]);

    // All messages
    foreach (string message in data) {
        Debug.Log(message);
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

Or, you can can subscribe to an event (`UnityAction`) that calls functions when data is received:

> [!CAUTION]
> Communication might be frequent because **`SerialConnection`** receives data on a separate thread, but these callbacks execute on Unity's main thread. Use **`SerialConnection.isOverwrite`** to only invoke this event on the most recent data received.

``` csharp
// Call an anonymous function when data is received
serialConnection.onDataReceivedEvent += (message) => {
    Debug.Log("Anonymous callback function");
    Debug.Log(message);
};

// Or, call a named function when data is received
serialConnection.onDataReceivedEvent += CallbackFunction;

static void CallbackFunction(string message)
{
    Debug.Log("Named callback function");
    Debug.Log(message);
}

// An example of the output this code produces when 3 messages are received:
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

## Send `string` data

``` csharp
// Send data without a line break
serialConnection.Send("Message 1.");
serialConnection.Send("Message 2.");

// Send data with a line break
serialConnection.SendAsLine("Message 3.");
serialConnection.SendAsLine("Message 4.");

// An example of the formatting this code produces:
/*
    Message 1.Message 2.

    Message 3.
    Message 4.
*/
```

## Manually configure a serial connection

> [!NOTE]
> A corresponding **`SerialConnectionLoader`** will configure a **`SerialConnection`** using values in the settings or the Inspector on startup.

``` csharp
// Configure the SerialConnection and serial port attributes
serialConnection.id = "Arduino Uno";
serialConnection.comPort = 5;
serialConnection.baudRate = SerialConnection.BaudRates._19200;
serialConnection.readTimeout = 10;
serialConnection.writeTimeout = 10;
serialConnection.isLogging = false;
```

## Manually open a serial connection

> [!NOTE]
> A corresponding **`SerialConnectionLoader`** will open a **`SerialConnection`** on startup.

``` csharp
// Open the serial port associated with this SerialConnection
serialConnection.Open();
```

## See also

* [SerialConnection class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_serial_connection.html)