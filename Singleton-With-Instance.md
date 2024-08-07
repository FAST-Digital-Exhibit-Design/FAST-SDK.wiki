The **`SingletonWithInstance`** class provides a simple singleton pattern 
for classes that inherit from `MonoBehaviour` *with* public access to the 
instance.

> [!WARNING]
> This implementation is not thread-safe.

Derive from this class to create your own customized **`SingletonWithInstance`** 
class.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

// Pass in the type of the derived class as the T template parameter
public class CustomSingleton : SingletonWithInstance<CustomSingleton>
{
    // Define your class here
}
```

## Properties

| Property | Description |
| :--- | :--- |
| Dont Detroy On Load | Set to `true` if this `GameObject` should not be destroyed when loading a new scene. |

## See also

* [SingletonWithInstance class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_singleton_with_instance.html)