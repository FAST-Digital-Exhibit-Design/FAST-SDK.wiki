The **`SingletonWithInstance`** class provides a simple singleton pattern 
for classes that inherit from `MonoBehaviour` ***with*** public static access to the 
instance.

> [!WARNING]
> This implementation is not thread-safe.

![Screenshot of SingletonWithInstance component in Inspector](images/SingletonWithInstance-Inspector.png)

## Properties

> [!NOTE]
> Properties not listed here are inherited from [**`Singleton`**](Singleton)

| Property | Description |
| :--- | :--- |
| Instance | Get a reference to the instance of this singleton object. |

## Access the instance

``` csharp
// Since the Instance is a static property, you can access it using the class name
CustomSingleton customSingleton = CustomSingleton.Instance;

// Do something with the instance
```

## Choosing between **`Singleton`** and **`SingletonWithInstance`**

This is a stylistic choice. Some people don't like the public static access that **`SingletonWithInstance`** has because it's basically a global accessor. In other classes that depend on the singleton, its usage may not be obvious and can be hidden from the class definition, function signatures, and the Inspector.

## Derive a custom **`SingletonWithInstance`**
The following example shows how to implement a custom class derived from **`SingletonWithInstance`**.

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

## See also

* [SingletonWithInstance class reference](https://fast-digital-exhibit-design.github.io/FAST-SDK-Documentation/class_f_a_s_t_1_1_singleton_with_instance.html)