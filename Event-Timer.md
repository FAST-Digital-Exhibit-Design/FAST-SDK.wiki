The **`EventTimer`** is a base class timer that either invokes a `UnityEvent` 
when time elapses or resets when an interrupt happens.

Derive from this class to create your own customized timers.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

public class CustomEventTimer : EventTimer
{
    // Add custom member functions and fields

    // Implement the required function that checks for an interrupt condition 
    // to determine if the timer will reset. Returns true if the timer will 
    // reset, false if the timer will keep going or not reset.
    protected override bool CheckForInterrupt()
    {
        bool isReset = false;

        // Add a custom check for an interrupt condition

        return isReset;
    }
}
```

![Screenshot of EventTimer component in Inspector](images/EventTimer-Inspector.png)

## Properties

| Property | Description |
| :--- | :--- |
| On Timer Elapsed | Calls the function(s) subscribed to this `UnityEvent` when the timer has elapsed. |
| Trigger On Start | Set to `true` if the **`EventTimer.OnTimerElapsed`** event should be invoked during **`EventTimer.Start()`**. |
| Timer Seconds | The duration of the timer in seconds. |

## See also

* [EventTimer class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_event_timer.html)