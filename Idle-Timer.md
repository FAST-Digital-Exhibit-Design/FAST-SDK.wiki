The **`IdleTimer`** is a timer component that invokes a `UnityEvent` when 
time elapses or resets when there is interaction input. This can be used 
to determine if an activity is idle or being used by a visitor.

![Screenshot of IdleTimer component in Inspector](images/IdleTimer-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`EventTimer`**](Event-Timer)

| Property | Description |
| :--- | :--- |
| Check Key Input | Set to `true` if mouse button or key presses should reset the timer. |
| Check Touch Input | Set to `true` if touches should reset the timer. |
| Check Serial Input | Set to `true` if serial communication should reset the timer. |
| Check Udp Input | Set to `true` if UDP communication should reset the timer. |

## See also

* [IdleTimer class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_idle_timer.html)