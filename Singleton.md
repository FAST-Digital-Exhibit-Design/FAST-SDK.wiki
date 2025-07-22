The **`Singleton`** class provides a simple singleton pattern for classes 
that inherit from `MonoBehaviour` ***without*** public static access to the instance.

> [!WARNING]
> This implementation is not thread-safe.

![Screenshot of Singleton component in Inspector](images/Singleton-Inspector.png)

## Properties

| Property | Description |
| :--- | :--- |
| Dont Detroy On Load | Set to `true` if this `GameObject` should not be destroyed when loading a new scene. |

## Access the instance
Access the instance as you would normally access any `Component` Unity. You can drag and drop an instance in the scene 
to a property in the Inspector. Or you can use a function like `GameObject.GetComponent` to programmatically retrieve it 
from a `GameObject`.

## Choosing between **`Singleton`** and **`SingletonWithInstance`**

This is a stylistic choice. Some people don't like the public static access that **`SingletonWithInstance`** has because it's basically a global accessor. In other classes that depend on the singleton, its usage may not be obvious and can be hidden from the class definition, function signatures, and the Inspector.

## Derive a custom **`Singleton`**
The following example shows how to implement a custom class derived from **`Singleton`**.

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using FAST;

// Pass in the type of the derived class as the T template parameter
public class CustomSingleton : Singleton<CustomSingleton>
{
    // Define your class here
}
```

## See also

* [Singleton class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_singleton.html)